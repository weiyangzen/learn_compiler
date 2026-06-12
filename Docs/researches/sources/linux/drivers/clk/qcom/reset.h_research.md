# Research: sources/linux/drivers/clk/qcom/reset.h

## Purpose
This header defines the lightweight data model for Qualcomm reset controllers used by the clock-controller subsystem. It is the contract between source files that describe reset layouts and the shared implementation in `reset.c`.

## Important APIs/data structures
- `struct qcom_reset_map`: one entry per reset line, carrying the target register, optional bit number, optional pulse delay, and optional explicit bitmask.
- `struct qcom_reset_controller`: runtime container holding the reset-map pointer, the backing `struct regmap *`, and the embedded `struct reset_controller_dev`.
- `to_qcom_reset_controller(r)`: convenience macro to recover the containing Qualcomm reset controller from the generic reset framework object.
- `extern const struct reset_control_ops qcom_reset_ops`: declaration for the shared reset operations implemented in `reset.c`.

## Control flow
- The header itself has no executable logic.
- Source drivers populate arrays of `qcom_reset_map`.
- The common Qualcomm clock-controller registration path constructs a `qcom_reset_controller` with the regmap and embedded framework object.
- Reset operations then use `to_qcom_reset_controller()` to recover this state at runtime.

## Dependencies
- `<linux/reset-controller.h>` for the reset framework types.
- Forward declaration of `struct regmap` because only the pointer type is needed here.

## Integration points
- Included by Qualcomm clock-controller source files that expose resets through `struct qcom_cc_desc`.
- Included by `reset.c`, which uses these layout definitions to implement the actual reset operations.
- The `bitmask` field allows source drivers to represent multi-bit reset groups without changing the shared logic.

## Risks
- The interface is intentionally small, so semantic correctness lives entirely in source-driver data tables; a wrong register or mismatched bit/bitmask cannot be caught here.
- The header allows both `bit` and `bitmask`; callers must follow the implicit convention that `bitmask` overrides `bit`.

## Test/build signals
- Build signal is broad reuse across Qualcomm CC drivers; header breakage would fan out quickly.
- There are no tests or runtime hooks in the header itself.
- Consistency between this header and `reset.c` is the main maintenance signal.
