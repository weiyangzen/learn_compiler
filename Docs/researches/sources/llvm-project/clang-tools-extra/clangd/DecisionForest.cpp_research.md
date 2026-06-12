# Research: sources/llvm-project/clang-tools-extra/clangd/DecisionForest.cpp

## Purpose
Evaluates clangd's generated completion-ranking decision forest when compiled in, or aborts with a clear error when decision forest support is disabled.

## Important APIs and Data Structures
The exported API is `evaluateDecisionForest(const SymbolQualitySignals &, const SymbolRelevanceSignals &, float Base)`. It fills a generated `Example` model input from quality and relevance signals and returns `DecisionForestScores` containing `ExcludingName` and `Total`.

## Control Flow
When `CLANGD_DECISION_FOREST` is false, the function prints to `llvm::errs()` and aborts. When enabled, it copies symbol properties into `Example`, derives scope/file proximity signals, computes context-word name matches, calls generated `Evaluate(E)`, exponentiates with `pow(Base, ...)`, applies manual adjustments for fix-its, forbidden symbols, and keywords, then multiplies by name-match score.

## Dependencies
Conditionally includes `Features.inc`, generated `CompletionModel.h`, and `Quality.h`; uses C math for exponentiation.

## Integration Points
Used by completion scoring to combine machine-learned ranking with existing name-match and quality/relevance signals.

## Risks
Feature macro mismatches can compile out the implementation unexpectedly. Generated model schema and `Example` setters must stay aligned with `SymbolQualitySignals` and `SymbolRelevanceSignals`. Manual penalties encode policy outside the training dataset and can skew ranking.

## Test and Build Signals
Build tests cover the disabled and enabled macro paths. Ranking tests should check forbidden symbols score zero, fix-it candidates are penalized, keywords get boosted, and total score remains name-match-rescorable.
