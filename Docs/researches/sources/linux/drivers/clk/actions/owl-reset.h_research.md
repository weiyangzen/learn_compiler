# Research: sources/linux/drivers/clk/actions/owl-reset.h

## Purpose
Declares the reset metadata and container type used by Owl CMU drivers when registering reset controllers.

## Important APIs/Data Structures
- `struct owl_reset_map`: register offset and bit mask.
- `struct owl_reset`: embeds `struct reset_controller_dev`, the reset map pointer, and `struct regmap *regmap`.
- Helper `to_owl_reset()`.
- Exported `owl_reset_ops`.

## Control Flow
This header supplies the structures that SoC drivers fill during probe. Runtime reset operations retrieve `struct owl_reset` from the generic reset-controller handle and then index the `reset_map` array.

## Dependencies
- Includes `linux/reset-controller.h`.
- Depends on `owl-reset.c` for the operation implementation.

## Integration Points
- SoC files allocate `struct owl_reset`, bind it to the descriptor’s reset table and regmap, and register it with `devm_reset_controller_register()`.
- `struct owl_clk_desc` in `owl-common.h` stores matching reset table pointers/counts.

## Risks
- The table stores bit masks rather than bit indices, so call sites must provide `BIT(n)` correctly.
- No per-entry metadata exists for reset polarity or pulse timing, limiting flexibility.

## Test/Build Signals
- Build signal is successful use by all Owl SoC drivers.
- Runtime signal is correct reset lookup and registration through the reset-controller framework.
