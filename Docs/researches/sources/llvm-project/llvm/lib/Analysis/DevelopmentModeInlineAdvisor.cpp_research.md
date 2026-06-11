# Research: sources/llvm-project/llvm/lib/Analysis/DevelopmentModeInlineAdvisor.cpp

Source group: `group-006252-77ffdf067254`
Grouped report: `Docs/researches/groups/group-006252-77ffdf067254_research.md`

## `sources/llvm-project/llvm/lib/Analysis/DevelopmentModeInlineAdvisor.cpp`
- Purpose: TFLite-backed “development mode” ML inline advisor for logging training data and optionally running a model-under-training.
- Key symbols/configuration:
  - Compiled only under `LLVM_HAVE_TFLITE`.
  - CLI opts: `-training-log`, `-ml-inliner-model-under-training`, `-ml-inliner-output-spec-override`, `-ml-inliner-trained-model-feed-prefix`.
  - `TrainingLogger` records features, optional extra model outputs, default decision, advised decision, and outcome.
  - `DevelopmentModeMLInlineAdvisor` switches between logging-only, inference+logging, and inference-only modes.
  - `LoggingMLInlineAdvice` hooks all outcome-reporting paths to emit one `InlineEvent`.
- Dependencies/integration:
  - Extends `MLInlineAdvisor`; uses `ModelUnderTrainingRunner`, `NoInferenceModelRunner`, `Logger`, `TensorSpec`, and training-only TF features.
  - Factory entrypoint is `getDevelopmentModeAdvisor`.
- Important behavior:
  - Input feature names are rewritten with a configurable feed prefix and augmented with training-only tensors.
  - Mandatory advice is always “inline” but is excluded from logging payloads.
  - If no model path is provided, the advisor uses `NoInferenceModelRunner` and logs default-policy decisions.
- Risks/study notes:
  - Entire implementation disappears when TFLite is unavailable.
  - The code asserts either inference or logging exists; “do nothing” mode is not allowed.
  - Output-spec contract is external JSON-driven and brittle if mismatched with the model.
