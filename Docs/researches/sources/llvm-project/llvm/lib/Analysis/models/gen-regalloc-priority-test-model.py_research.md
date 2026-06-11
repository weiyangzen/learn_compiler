# Research: sources/llvm-project/llvm/lib/Analysis/models/gen-regalloc-priority-test-model.py

Source group: `group-006262-a59f8f66afc3`
Grouped report: `Docs/researches/groups/group-006262-a59f8f66afc3_research.md`

## `sources/llvm-project/llvm/lib/Analysis/models/gen-regalloc-priority-test-model.py`
- Purpose: generates a mock SavedModel for register-allocation priority tests; output is a float priority computed as a sum of visible features.
- Important symbols: `POLICY_DECISION_LABEL = "priority"`, per-live-interval feature lists (`li_size`, `stage`, `weight`), context features (`discount`, `reward`, `step_type`), and `build_mock_model()` which casts/sums all features and adds `module.var`.
- Dependencies: TensorFlow SavedModel APIs and LLVM ML regalloc consumers that expect a scalar float output plus matching `output_spec.json`.
- Integration role: deterministic priority-policy stub that exercises the input/output ABI more realistically than a pure constant because it reads every provided feature.
- Risks: comments are slightly inconsistent with behavior; all interface validation is via asserts; as with the eviction model, the dummy TF variable is part of the loading workaround.
- Study notes: this script is useful for understanding the expected regalloc-priority feature surface because it explicitly partitions live-interval features from generic RL context features.
