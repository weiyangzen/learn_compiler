# Research: sources/linux/drivers/clk/ingenic/pm.h

## Purpose
This header declares the shared PM helper used by Ingenic CGU implementations. It provides the forward declaration of `struct ingenic_cgu` and the prototype for `ingenic_cgu_register_syscore()`, keeping SoC-specific files decoupled from the internals of `pm.c`.

## Important APIs and data structures
- Forward declaration: `struct ingenic_cgu`.
- Public helper prototype: `void ingenic_cgu_register_syscore(struct ingenic_cgu *cgu);`.

## Control flow
- There is no runtime logic in the header.
- SoC-specific CGU files include it and call `ingenic_cgu_register_syscore()` after their clocks have been registered.

## Dependencies
- Shared Ingenic CGU runtime type from `cgu.c`/`cgu.h`.
- Implementation in `pm.c`.

## Integration points
- Included by every Ingenic SoC file here that wants the common low-power-mode syscore behavior.
- Keeps PM wiring as an explicit opt-in step in each SoC init function.

## Risks
- The API surface is intentionally tiny, so any future need for richer PM coordination would require header growth and widespread caller updates.
- Because it exposes only a registration hook, the header does not communicate the single-global-instance assumption used internally by `pm.c`.

## Test/build signals
- Build signal is successful inclusion from all SoC-specific clock files.
- Runtime signal is indirect and depends on `pm.c` being called from those users.
- No selftests or compile-time assertions are present.
