# Research: sources/llvm-project/llvm/lib/Analysis/models/gen-inline-oz-test-model.py

Source group: `group-006262-a59f8f66afc3`
Grouped report: `Docs/researches/groups/group-006262-a59f8f66afc3_research.md`

## `sources/llvm-project/llvm/lib/Analysis/models/gen-inline-oz-test-model.py`
- Purpose: generates a mock TensorFlow SavedModel for LLVM inlining tests; the model is a thin `tf.function` that always returns a constant inlining decision.
- Important symbols: `POLICY_DECISION_LABEL = "inlining_decision"`, `POLICY_OUTPUT_SPEC`, `get_input_signature()` listing scalar int64/float32/int32 features, `build_mock_model()`, and `main()` where optional `"never"` flips advice from `1` to `0`.
- Dependencies: TensorFlow SavedModel APIs, filesystem writes via `os.path.join`, and LLVM-side consumers expecting both the SavedModel signature name `"action"` and a sidecar `output_spec.json`.
- Integration role: test fixture generator for MLGO inline-optimizer paths; it matches the expected feature names and output schema without needing a real neural model.
- Risks: the feature list is hard-coded and must track LLVM’s inliner feature schema exactly; asserts are the only CLI validation; `importlib.util` is imported but unused.
- Study notes: the real contract is the combination of `TensorSpec` names/dtypes plus `output_spec.json`; the model body itself is intentionally trivial.
