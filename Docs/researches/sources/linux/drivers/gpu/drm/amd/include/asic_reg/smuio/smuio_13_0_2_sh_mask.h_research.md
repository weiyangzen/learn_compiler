# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_13_0_2_sh_mask.h

## Purpose
`smuio_13_0_2_sh_mask.h` is a generated-style SMUIO 13.0.2 field definition header. It gives C preprocessor names for bit shifts and masks used to extract or compose fields inside SMUIO registers; it does not define register offsets, storage, functions, or executable logic.

## Important APIs/data structures
- Header guard: `_smuio_13_0_2_SH_MASK_HEADER`.
- Defines `__SHIFT` and `_MASK` constants for fields in the `smuio_smuio_SmuSmuioDec` and `smuio_smuio_pwr_SmuSmuioDec` address blocks.
- Covers SVI telemetry fields such as `SMUSVI0_TEL_PLANE0__SVI0_PLANE0_IDDCOR_MASK`, current VID, and `SMUIO_MCM_CONFIG` topology/package fields.
- Covers two CKSVII2C controller field families, `CKSVII2C_*` and `CKSVII2C1_*`, including control, target/slave address, data command, SCL timing, interrupt status/mask, FIFO level, SDA hold/setup, enable status, spike length, and component parameter fields.
- Covers reset, power-management, graphics miscellaneous, ROM, GPIO, pinstrap, scratch-register, golden TSC, power-good gap, display-timer, and power interrupt-handler fields.

## Control flow
There is no runtime control flow. Consumers include this header alongside the matching offset header, read or write a register through the driver register-access layer, then use these constants to isolate fields, usually by masking and shifting. The field layout implies common access patterns: configure I2C before enabling it, poll I2C status/FIFO fields, clear interrupt sources through clear registers, select ROM command/data fields, and acknowledge GPIO or display-timer interrupt bits.

## Dependencies
This header is self-contained apart from normal C preprocessing. Its semantic dependency is the SMUIO 13.0.2 register map: every shift/mask name must match the hardware register layout and the corresponding offset header used by the including code. The macros depend on callers using integer operations wide enough for 32-bit register values.

## Integration points
The file integrates with AMD GPU SMUIO code that needs field-level access to SMUIO registers. It is especially relevant to code that handles SMU I2C controllers, ROM/BIOS access, GPIO/pinstrap state, package topology, power-good timing, scratch registers, display-timer interrupts, and SMUIO reset or halt controls. It should be paired with SMUIO 13.0.2 offsets rather than headers for adjacent SMUIO revisions.

## Risks
- The file is purely declarative, so a wrong mask or shift compiles cleanly but can silently misprogram hardware.
- Many names are reused across SMUIO revisions with different field positions; mixing this header with another revision's offsets is a realistic integration hazard.
- Some registers are represented only by comments without field masks, which means consumers may treat them as read side-effect, write side-effect, or full-register fields outside this header's help.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` require care with signedness and type promotion in callers.
- Interrupt, reset, ROM command, and clock-gating fields are hardware-sensitive; incorrect writes can lose events, stall access, or affect device power/reset behavior.

## Test/build signals
Build signals are successful preprocessing and compilation of any code that includes the header with the matching SMUIO 13.0.2 offset definitions. Useful static checks include verifying each `__SHIFT` has a matching `_MASK` where the register exposes named fields and confirming no duplicate macro names conflict with other included revision headers. Runtime confidence comes from correct I2C transactions, sane topology/package reads, successful ROM register access, expected GPIO interrupt behavior, and stable display-timer/power interrupt handling on SMUIO 13.0.2 hardware.
