# Research: sources/linux/security/ipe/eval.c
## Purpose
This file implements IPE policy evaluation: building runtime context from files and LSM blobs, evaluating trust-provider properties, selecting the matching rule/default, auditing the decision, and enforcing deny results.

## Important APIs/Data Structures
- `ipe_active_policy` is the RCU-protected active policy pointer.
- `success_audit` and `enforce` are module parameters controlling audit volume and permissive/enforcing behavior.
- `ipe_build_eval_ctx()` populates `struct ipe_eval_ctx` from a file, operation, and hook.
- `ipe_evaluate_event()` is the main policy decision API.
- Property evaluators cover boot-verified, dm-verity root hash/signature, and fs-verity digest/builtin signature depending on configuration.

## Control Flow
Hooks build an evaluation context and call `ipe_evaluate_event()`. The evaluator reads the active policy under RCU, allows if none is active, handles invalid operations through the global default, walks rules for the operation and requires all properties in a rule to match, falls back to operation default or global default, audits the selected decision, and returns `-EACCES` for deny only when enforcement is enabled.

## Dependencies
The file depends on IPE policy structures, audit helpers, LSM blob accessors from `ipe.c`, dm-verity integrity data saved by hooks, fs-verity APIs, digest helpers, RCU, and module parameter infrastructure.

## Integration Points
All IPE LSM hooks call into this evaluator. Policy activation in `policy.c` updates `ipe_active_policy`. Securityfs toggles `success_audit` and `enforce` in `fs.c`.

## Risks
A missing active policy permits access. Disabled optional trust providers make their property evaluators return false, which can change policy behavior. Rule order matters because the first matching rule wins. Permissive mode still audits denies but returns success.

## Test/Build Signals
Signals include allow-without-policy, deny under enforcing mode, allow under permissive mode, success audit gating, correct operation-default/global-default fallback, and property matches for initramfs, dm-verity, and fs-verity configurations.
