# Research: sources/linux/arch/powerpc/include/asm/fsl_lbc.h

## Purpose
Describes the Freescale Local Bus Controller programming model, including chip-select banks, controller registers, NAND/FCM fields, and UPM pattern helpers. It is the primary register contract for local bus, flash, and UPM clients.

## Important APIs/Data Structures
- `struct fsl_lbc_bank` and `struct fsl_lbc_regs` map controller registers and register fields.
- `struct fsl_upm` represents a UPM instance and pattern access state.
- `struct fsl_lbc_ctrl` stores controller-global state such as locks and cached registers.
- Helper APIs include `fsl_lbc_addr()`, `fsl_lbc_find()`, `fsl_upm_find()`, `fsl_upm_run_pattern()`, and inline `fsl_upm_start_pattern()/fsl_upm_end_pattern()`.

## Control Flow
- Drivers identify the relevant bank or UPM block, compute controller-local addresses, then program BR/OR/FMR/FIR/FCR-style fields.
- UPM clients wrap scripted transactions by calling `fsl_upm_start_pattern()`, issuing accesses, and finishing with `fsl_upm_end_pattern()`.
- Controller-global services and suspend support are kept in the out-of-line implementation referenced by `fsl_lbc_ctrl_dev`.

## Dependencies
- Uses Linux MMIO, device, compiler, and spinlock facilities.
- Assumes big-endian register layout through `__be32` and related types.

## Integration Points
- NAND, local-bus memory, and UPM-backed device drivers rely on these register layouts and helpers.
- Power-management code can use the controller state cache when `CONFIG_SUSPEND` is enabled.

## Risks
- This header is register-dense; field misuse can break flash timing or chip-select decode in nonobvious ways.
- Endianness assumptions are explicit and must match the hardware view.
- Pattern-mode helpers expose stateful sequences that are fragile if interrupted or nested incorrectly.

## Test/Build Signals
- Build coverage comes from many local-bus and NAND drivers.
- Runtime failures usually appear as bus timeouts, ECC faults, or incorrect chip-select behavior.
- The inline helpers are simple, so most verification depends on register-level integration testing.
