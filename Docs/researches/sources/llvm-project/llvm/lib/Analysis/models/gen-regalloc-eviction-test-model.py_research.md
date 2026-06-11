# Research: sources/llvm-project/llvm/lib/Analysis/models/gen-regalloc-eviction-test-model.py

Source group: `group-006262-a59f8f66afc3`
Grouped report: `Docs/researches/groups/group-006262-a59f8f66afc3_research.md`

## `sources/llvm-project/llvm/lib/Analysis/models/gen-regalloc-eviction-test-model.py`
- Purpose: builds a mock SavedModel for register-allocation eviction tests that always selects the first evictable live range.
- Important symbols: `POLICY_DECISION_LABEL = "index_to_evict"`, `PER_REGISTER_FEATURE_LIST = ["mask"]`, `NUM_REGISTERS = 33`, `get_input_signature()` returning a dict of vector specs, and `build_mock_model()` using `argmax(mask)`.
- Dependencies: TensorFlow, SavedModel export, and LLVM’s ML regalloc test harness expecting the `"action"` signature and `output_spec.json`.
- Integration role: emulates the eviction-policy ABI, especially the per-register mask input and scalar int64 output, for deterministic tests.
- Risks: `NUM_REGISTERS` is fixed in the script; schema drift would silently invalidate tests; the dummy `module.var` exists only to satisfy TF C API expectations, so removing it may break downstream loading.
- Study notes: unlike the inline model, this model’s signature is a dictionary input, which matters for any consumer reproducing the same SavedModel call convention.
