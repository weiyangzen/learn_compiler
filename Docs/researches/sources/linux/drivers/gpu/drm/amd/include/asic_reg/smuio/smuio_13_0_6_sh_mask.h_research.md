# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_13_0_6_sh_mask.h

## Purpose

This generated AMDGPU SMUIO 13.0.6 register header defines bit-field shift and mask macros for SMUIO reset, time-stamp counter, software timer, miscellaneous, I2C, ROM, and GPIO address blocks. It contains no executable logic; its purpose is to let driver code compose, isolate, and test hardware register fields without hard-coded bit positions.

The file is the field-layout companion to an SMUIO 13.0.6 offset header. Register offsets tell callers where to read or write, while this file tells them which bits inside each 32-bit register are meaningful for a named field.

## Important APIs/Data Structures

- Header guard: `_smuio_13_0_6_SH_MASK_HEADER`.
- The public API surface is a set of C preprocessor macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Reset fields cover `SMUIO_MP_RESET_INTR` and `SMUIO_SOC_HALT`, including watchdog force power-ok and reset enable bits.
- TSC fields cover `PWROK_REFCLK_GAP_CYCLES`, golden TSC increment/count upper and lower words, SOC golden TSC shadow registers, and `SOC_GAP_PWROK`.
- Software timer fields cover display timer count, enable/disable, mask, status acknowledge, interrupt type/mode, debug status, global pulse width, and power interrupt-handler credit/trigger masks.
- Miscellaneous fields cover `SMUIO_MCM_CONFIG`, `IP_DISCOVERY_VERSION`, and scratch registers `SCRATCH_REGISTER0` through `SCRATCH_REGISTER7`.
- I2C fields define two controller banks: `CKSVII2C_*` and `CKSVII2C1_*`. They include controller configuration, target/slave address, data command bits, SCL timing counts, interrupt status/mask/raw bits, FIFO thresholds and levels, enable/status, SDA hold/setup, spike length, component parameters, component version/type, and `SMUIO_PWRMGT` I2C clock-gating bits.
- ROM fields cover SPI ROM control/status, page mirror control, ROM index/data/start, software command/status/control, and `ROM_SW_DATA_1` through `ROM_SW_DATA_64`.
- GPIO fields cover pad software interrupt status, mask, output/input state, transmit impedance, enable, receive selection, pull-up/pull-down, pin straps, interrupt status/ack/enable/type/polarity, PCC GPIO select, S0/S1 and SMIO controls, open-drain selection, and GPIO interrupt routing/status registers.

## Control Flow

There is no runtime control flow in this header. The practical flow in consumers is compile-time symbol selection:

1. Include the SMUIO 13.0.6 offset and shift/mask headers selected by ASIC-specific code.
2. Read a register through the AMDGPU register-access path using a `reg...` offset macro from the companion offset header.
3. Apply this file's `..._MASK` and `...__SHIFT` macros to extract a field, or compose a masked field value before writing a register.
4. Preserve unrelated or reserved fields unless the hardware sequence explicitly calls for changing them.

Because many registers have write-one-to-acknowledge, enable/disable, clock-gating, or hardware-status semantics, the field macros describe bit layout but do not encode sequencing rules.

## Dependencies

- This header has no direct includes and defines no functions, structs, or enums.
- It depends on AMDGPU generated-register naming conventions and on consumers pairing it with the matching SMUIO 13.0.6 register offset definitions.
- Hardware access is supplied outside this file by AMDGPU MMIO/SMN register helpers and ASIC selection logic.
- The numeric field definitions assume 32-bit register values and the SMUIO address blocks named in the file comments.

## Integration Points

- Reset and halt fields integrate with SMUIO reset handling and watchdog-driven power/reset controls.
- TSC fields integrate with golden timestamp configuration and shadow reads used for timing, synchronization, or power sequencing.
- Display timer and `PWR_IH_CONTROL` fields integrate with power/display timer interrupts and the interrupt-handler trigger path.
- Scratch and IP discovery fields provide firmware/driver handoff, diagnostics, and hardware identification touch points.
- I2C and I2C1 fields integrate with SMU-side I2C controller setup, timing, interrupt handling, FIFO management, DMA capability reporting, and controller enable/disable status.
- ROM fields integrate with GPU option ROM access through indexed data registers, SPI timing controls, and software command/status registers.
- GPIO fields integrate with pad configuration, strap reads, interrupt routing, SW-initiated GPIO interrupts, SMIO value selection, and open-drain behavior.

## Risks

- Pairing these SMUIO 13.0.6 field macros with offsets from another SMUIO revision can compile cleanly but operate on the wrong fields.
- Several names expose reserved or override bits, especially in ROM and GPIO control registers. Callers should preserve reserved fields and use read-modify-write patterns where appropriate.
- Full-width masks such as scratch, ROM data, component version/type, and select registers do not validate protocol-level values.
- The two I2C controller banks are similar but not identical in field names: the second bank often uses `IC1`, `TX1`, `RX1`, or similar field names. Copying macros between banks can create undefined macro references or wrong-field assumptions.
- Interrupt and acknowledge fields can have side effects. Unmasked writes to timer, I2C, ROM software status, or GPIO interrupt registers can lose events, acknowledge pending status, or change enable state unintentionally.
- GPIO masks frequently cover only lower 29 or 31 bits, with software-initiated interrupt bits at bit 31 in some registers. Loops that assume every GPIO bit is a pad bit may mishandle the special software interrupt bit.

## Test/Build Signals

- Build signal: AMDGPU code for SMUIO 13.0.6 should compile without undefined `...__SHIFT` or `..._MASK` symbols when using these register fields.
- Header hygiene signal: duplicate inclusion should be harmless because of `_smuio_13_0_6_SH_MASK_HEADER`.
- Register-integration signal: runtime tests on matching hardware should cover reset interrupt reads, TSC reads, display timer interrupt setup/acknowledge, I2C controller enable/status paths, ROM indexed reads, and GPIO interrupt/status handling.
- Regression signal: likely failures appear as SMU-side I2C timeouts, wrong ROM read data, missed or stuck GPIO/display-timer interrupts, bad strap interpretation, incorrect golden TSC values, or reset/watchdog behavior changes rather than standalone unit-test failures.
