# Research: sources/llvm-project/llvm/lib/Analysis/models/saved-model-to-tflite.py

Source group: `group-006262-a59f8f66afc3`
Grouped report: `Docs/researches/groups/group-006262-a59f8f66afc3_research.md`

## `sources/llvm-project/llvm/lib/Analysis/models/saved-model-to-tflite.py`
- Purpose: converts an MLGO TensorFlow SavedModel directory into a TFLite model directory and copies `output_spec.json` alongside the converted model.
- Important symbols: `main(argv)`, `tf.lite.TFLiteConverter.from_saved_model(sm_dir)`, `converter.target_spec.supported_ops = [tf.lite.OpsSet.TFLITE_BUILTINS]`, and output naming `model.tflite`.
- Dependencies: TensorFlow Lite conversion APIs, filesystem helpers in `tf.io.gfile`, and an existing SavedModel exported in the ABI expected by LLVM MLGO.
- Integration role: build/packaging utility for deploying test or production models to environments that consume TFLite instead of SavedModel.
- Risks: conversion options are minimal and may fail on unsupported ops; `greedy_policy` is imported but unused; only `output_spec.json` is preserved, so any other sidecar metadata would be dropped.
- Study notes: this script is format conversion only; it does not inspect or validate model semantics beyond successful TFLite conversion.
