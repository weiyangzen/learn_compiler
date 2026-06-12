# Research: sources/linux/drivers/pinctrl/aspeed/pinmux-aspeed.c

## Purpose

This file implements the shared Aspeed pinmux expression evaluator. It reads hardware register fields through regmap and determines whether a signal descriptor or an entire signal expression is currently in its enabled or disabled state.

## Important APIs/data structures

- `aspeed_pinmux_ips[]` maps the pinmux IP indices `ASPEED_IP_SCU`, `ASPEED_IP_GFX`, and `ASPEED_IP_LPC` to debug labels.
- `aspeed_sig_desc_eval()` evaluates one `struct aspeed_sig_desc` against a regmap by reading the descriptor register, masking and shifting the field, and comparing it with either `desc->enable` or `desc->disable`.
- `aspeed_sig_expr_eval()` evaluates one `struct aspeed_sig_expr`. If the SoC-specific operations provide `.eval`, that callback is used; otherwise all descriptors in the expression must evaluate true for the requested state.
- `aspeed_sig_desc_print_val()` provides debug output for desired and observed register field values.

## Control flow

When common mux code wants to know whether an expression is already enabled or disabled, it calls `aspeed_sig_expr_eval()`. The default path iterates `expr->descs`, calls `aspeed_sig_desc_eval()` for each descriptor using `ctx->maps[desc->ip]`, and returns early on the first descriptor that is false or errors. If all descriptors match the requested state, the expression evaluates true.

Descriptor evaluation first validates that the regmap exists, then reads the raw register. Because many fields are multi-bit and may contain values that are neither the enable nor disable state for the requested function, the comparison is explicit rather than boolean.

## Dependencies

The file depends on `pinmux-aspeed.h` for descriptor, expression, and context definitions, and on Linux regmap and bit helpers through that header. It assumes the caller has populated `struct aspeed_pinmux_data.maps` with the regmap for every IP referenced by descriptors.

## Integration points

The evaluator is used by `pinctrl-aspeed.c` before and after mux writes: common code checks whether an expression needs to be changed, and SoC-specific setters can re-evaluate after writing to confirm success. SoC files can override expression evaluation through `struct aspeed_pinmux_ops.eval` when hardware needs custom logic.

## Risks

A missing regmap returns `-ENODEV`, so descriptor IP indices must match populated maps. Multi-bit fields require accurate `mask`, `enable`, and `disable` values; otherwise an expression may be reported false even after a write, or a conflicting function state may be misread. The debug label array must remain aligned with the IP index macros from the header.

## Test/build signals

Build signals are successful compilation with all Aspeed SoC files that include `pinmux-aspeed.h`. Runtime signals include descriptor evaluation returning 1 for known enabled and disabled states, 0 for unrelated multi-bit states, and negative errors for missing regmaps or regmap read failures. Mux set paths that re-evaluate expressions provide end-to-end coverage of this evaluator.
