# Chapter 2: The Statistics of Machine Learning

这是一个可独立执行的统计学习（statistical learning）学习样例，以 Giovanni Cerulli 教材第 2 章为脉络，用原创代码、实验和中文讲解连接核心的 machine-learning concepts。完整内容请直接打开 [notebooks/chapter2_statistics_of_ml.ipynb](notebooks/chapter2_statistics_of_ml.ipynb)。

## 内容

- prediction vs. inference、fitting vs. prediction、predictability vs. interpretability 三组 trade-offs；
- regression metrics 与 classification metrics，包括类别不平衡时的 confusion matrix、ROC-AUC 和 Average Precision；
- bias–variance、overfitting、class imbalance，以及安全的 sampling boundary；
- AIC、BIC、Bootstrap/OOB、cross-validation（CV）与 hyperparameter tuning；
- supervised、unsupervised、reinforcement、online 与 ensemble learning modes，以及 data limitations、leakage、distribution shift 和其他 failure modes。

Notebook 含六句注明作者和页码的短引文，作为概念讨论的起点；其余代码、图表与讲解均为本项目原创。项目没有复制教材插图。

## 运行

CI 使用 Python 3.11；本地支持 Python 3.11–3.13。推荐在项目根目录创建并激活独立环境：

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --prefix "$VIRTUAL_ENV" --name chapter2-ml --display-name "Chapter 2 ML (.venv)"
python -m jupyter lab notebooks/chapter2_statistics_of_ml.ipynb
```

`ipykernel install` 会在当前 project venv 内创建独立 kernelspec，并把项目 `.venv` interpreter 的 absolute path 写入其中。Notebook metadata 已选择 `chapter2-ml`；完成上述注册后，Jupyter Lab 会通过该 kernelspec 使用 project interpreter。打开 notebook 后请检查 kernel indicator：若显示的不是 `Chapter 2 ML (.venv)`，请切换到该 kernel。

激活同一个 virtual environment 后，可从干净状态执行整本 notebook：

```bash
python -m jupyter nbconvert \
  --to notebook \
  --execute notebooks/chapter2_statistics_of_ml.ipynb \
  --output chapter2-local-check.ipynb \
  --output-dir /tmp \
  --ExecutePreprocessor.kernel_name=chapter2-ml \
  --ExecutePreprocessor.timeout=600
```

请先激活 `.venv`，使用 `python -m jupyter` 启动项目安装的 Jupyter，并通过 `--ExecutePreprocessor.kernel_name=chapter2-ml` 明确选择上述 project kernel。需要确认 interpreter 和 kernelspec 时可运行：

```bash
python --version
python -c "import sys; print(sys.executable)"
python -m jupyter kernelspec list
```

## 可复现性与数据

- 所有随机实验均使用固定 seeds。
- 数据全部由 notebook 合成或由已安装 package 生成。
- 执行过程不访问 network、API 或 private data。
- 普通笔记本电脑上完整执行预计少于一分钟；当前参考运行约 9 秒。
- GitHub 中保存 notebook outputs，便于直接阅读结果。
- GitHub Actions 从干净的 Python 3.11 环境安装固定依赖并完整执行 notebook。

## 独立学习与版权说明

本项目是基于教材第 2 章组织的独立学习样例，不是原书的复制或官方配套材料。Notebook 仅使用六句注明出处及页码的短引文；教材及引文版权归原作者和出版方所有。仓库的 MIT License 仅适用于本仓库的原创代码与文字内容，不授予教材内容的权利。

完整书目信息：

> Cerulli, G. (2023). *Fundamentals of Supervised Machine Learning: With Applications in Python, R, and Stata*. Statistics and Computing. Springer. <https://doi.org/10.1007/978-3-031-41337-7>
