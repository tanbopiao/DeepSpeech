Status
======

This project is now discontinued.

Project DeepSpeech
==================

.. image:: https://readthedocs.org/projects/deepspeech/badge/?version=latest
   :target: https://deepspeech.readthedocs.io/?badge=latest
   :alt: Documentation


.. image:: https://github.com/mozilla/DeepSpeech/actions/workflows/macOS-amd64.yml/badge.svg
   :target: https://github.com/mozilla/DeepSpeech/actions/workflows/macOS-amd64.yml
   :alt: macOS builds

.. image:: https://github.com/mozilla/DeepSpeech/actions/workflows/lint.yml/badge.svg
   :target: https://github.com/mozilla/DeepSpeech/actions/workflows/lint.yml
   :alt: Linters

.. image:: https://github.com/mozilla/DeepSpeech/actions/workflows/docker.yml/badge.svg
   :target: https://github.com/mozilla/DeepSpeech/actions/workflows/docker.yml
   :alt: Docker Images


DeepSpeech is an open-source Speech-To-Text engine, using a model trained by machine learning techniques based on `Baidu's Deep Speech research paper <https://arxiv.org/abs/1412.5567>`_. Project DeepSpeech uses Google's `TensorFlow <https://www.tensorflow.org/>`_ to make the implementation easier.

Documentation for installation, usage, and training models are available on `deepspeech.readthedocs.io <https://deepspeech.readthedocs.io/?badge=latest>`_.

For the latest release, including pre-trained models and checkpoints, `see the latest release on GitHub <https://github.com/mozilla/DeepSpeech/releases/latest>`_.

For contribution guidelines, see `CONTRIBUTING.rst <CONTRIBUTING.rst>`_.

For contact and support information, see `SUPPORT.rst <SUPPORT.rst>`_.


---

## 保存说明（tanbopiao 保存线收编）

> 本仓库为 tanbopiao 保存线收编仓（2026-12-01 落位），用于架构研究与深读，文章发布于 huodouai.com 生态社区（agentcontent 频道）；不用于对外服务分发。

- 上游：mozilla/DeepSpeech（已归档，末次提交 2025-06）
- 许可：MPL-2.0（归外，弱传染按文件隔离，可按许可对外服务）
- 保存定位：端侧语音识别引擎的保存样本：RNN-T/CTC 训练管线＋跨平台推理运行时（含 ARM 量化部署）的完整工程化实现
- 保存价值：语音识别从训练到端侧部署的全链路参照；模型量化与嵌入式推理工程样本
- 利用方案：深读（RNN-T 管线与量化部署）；粤语语音产线识别基线参照；考题待提炼
