# Research: sources/linux/drivers/pinctrl/aspeed/pinmux-aspeed.h

## Purpose

This header defines the Aspeed data model and macro system for describing complex SoC pinmux behavior. Its long comment documents why Aspeed pins require priority-ordered signal expressions instead of simple one-bit function selection, and the declarations below provide the structures and macros used by SoC-specific pin tables.

## Important APIs/data structures

- IP indices `ASPEED_IP_SCU`, `ASPEED_IP_GFX`, `ASPEED_IP_LPC`, and `ASPEED_NR_PINMUX_IPS` index the regmap array in `struct aspeed_pinmux_data`.
- `struct aspeed_sig_desc` describes one register field: IP block, register offset, mask, enable value, and disable value.
- `struct aspeed_sig_expr` describes one function's signal on one pin as an AND of signal descriptors.
- `struct aspeed_pin_desc` stores a pin name and a priority-ordered array of expression lists. Each priority level ORs its expressions.
- Macro families `SIG_DESC_*`, `SIG_EXPR_*`, `PIN_DECL_*`, `GROUP_DECL`, `FUNC_DECL_*`, `FUNC_GROUP_DECL`, `ASPEED_PINCTRL_GROUP`, and `ASPEED_PINCTRL_FUNC` generate the static descriptor tables used by SoC files.
- `struct aspeed_pin_group` and `struct aspeed_pin_function` are the framework-facing group/function table entries.
- `struct aspeed_pinmux_ops` lets SoC files provide expression evaluation and set callbacks.
- `struct aspeed_pinmux_data` carries device pointer, regmaps, ops, groups, and functions.
- `aspeed_sig_expr_set()` is an inline dispatch to `ctx->ops->set()`.

## Control flow

SoC files use the macros to declare descriptors, expressions, expression lists, priority lists, groups, and function-to-group mappings. At runtime, the common pinctrl code walks `struct aspeed_pin_desc.prios` to disable higher-priority expressions and enable the expression matching a requested function. Expression evaluation is implemented in `pinmux-aspeed.c`, while expression writing is supplied by each SoC through `struct aspeed_pinmux_ops`.

## Dependencies

The header includes Linux regmap support and expects Linux bit macros such as `BIT_MASK()` and `GENMASK()` to be available to users. It is included by `pinctrl-aspeed.h`, common pinmux evaluation code, and SoC-specific Aspeed pinctrl files.

## Integration points

The macro-generated `PIN_SYM(name_)` objects are referenced by `ASPEED_PINCTRL_PIN()` in `pinctrl-aspeed.h`. The generated group/function tables are exposed through common pinctrl callbacks. The `maps` array connects descriptor IP identifiers to actual regmap instances populated during probe.

## Risks

The macro system is intentionally dense. It catches some copy/paste errors by generating duplicate symbols, but it can be hard to review priority ordering, aliasing, and group membership. GPIO support depends on naming conventions documented here: pin-specific GPIO expressions should use signal names beginning with `GPI` and matching function names. Incorrect enable/disable values in multi-bit descriptors can leave a signal in neither state and cause mux operations to fail later.

## Test/build signals

Compilation is a strong signal because duplicate generated symbols, missing aliases, or malformed declarations tend to fail the build. Runtime validation should cover pins with one descriptor, multiple descriptors, multiple expressions for one signal, GPIO-as-default pins, and pins where GPIO is not the lowest-priority function.
