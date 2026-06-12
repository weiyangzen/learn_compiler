# Research: sources/linux/arch/arm64/boot/dts/freescale/imx93-pinfunc.h

## Purpose

This header provides the i.MX93 pin multiplexing symbol table for Linux ARM64 devicetrees. Its purpose matches the i.MX91 variant: it exposes one macro per pad/function combination so DTS authors can declare pinctrl groups using stable symbolic names instead of hard-coded register tuples. The file captures the SoC’s mux register offsets, pad config register offsets, optional input-select registers, alternate-function numbers, and daisy values.

## Important APIs/data structures

- The documented tuple `<mux_reg conf_reg input_reg mux_mode input_val>` is the key data contract.
- Each `MX93_PAD_*__*` macro is a declarative API used inside `fsl,pins` properties.
- Macro namespaces reflect SoC resources such as JTAG/DAP, GPIO banks, media/display interfaces, LPI2C, LPSPI, LPUART, TPM, PDM, SAI, USDHC, SPDIF, CAN, watchdog, and clock/export functions.
- Compared with i.MX91, this header uses uppercase hex and occasionally higher mux mode values like `0x11` and `0x16`, which indicates that alternate-function encoding is SoC-specific rather than normalized across families.
- The file length of 623 lines suggests a smaller or less expanded mux map than i.MX91 and much smaller than i.MX94.

## Control flow

The header itself has no executable flow. Its data participates in the normal Linux devicetree-to-driver path:

1. A DTS includes `imx93-pinfunc.h`.
2. Pin groups reference `MX93_PAD_*__*` macros in `fsl,pins`.
3. The DT compiler emits raw cells into the device tree blob.
4. The i.MX pinctrl driver reads the cells and programs mux registers, pad control registers, and input select registers.

The internal layout of the file proceeds linearly through pad banks. The tail confirms the table ends with PDM, SAI, and watchdog definitions, which is consistent with a generated hardware inventory rather than hand-written functional code.

## Dependencies

- Depends on Linux devicetree preprocessing and the NXP/Freescale i.MX pinctrl binding semantics.
- Depends on matching register maps in the i.MX93 pinctrl driver and SoC integration code.
- Depends on board DTS authors supplying appropriate pad-control configuration words in addition to these mux tuples.
- Likely derived from hardware database generation inputs shared with vendor reference materials or BSP tooling.

## Integration points

- Directly integrated by i.MX93 board `.dts` and shared `.dtsi` files.
- Indirectly integrated with any driver whose device node requires pinctrl states, including serial, SPI, I2C, audio, storage, timer, and media/display devices.
- Many macros expose mutually exclusive reuse of the same pad across subsystems, so integration is fundamentally a board-level resource-allocation decision.
- The file also integrates with boot-time diagnostics: if a peripheral’s expected input path is wrong, the associated `input_reg` and `input_val` from this table are a primary place to investigate.

## Risks

- The most significant risk is using macros from a closely related SoC header such as i.MX91, because names are similar but register offsets and select values differ.
- Nonlinear mux mode values such as `0x11` and `0x16` increase the chance of mistaken assumptions in external scripts or manual review.
- Entries with `0x0000` input registers require trust that no daisy programming is needed; if the source table is wrong, failures may only appear on receive paths.
- Since the file is macro-only, compile-time checking is minimal: malformed hardware mappings still preprocess successfully.
- Peripheral alternatives concentrated on shared GPIO pads mean board overlays can accidentally create conflicting pinctrl states that compile cleanly but fail at runtime.

## Test/build signals

- The header is syntactically healthy: SPDX, include guards, tuple documentation, and a clean `#endif`.
- The last definitions cover watchdog-related pads, which is a useful signal that the generated table is complete.
- The absence of C code means the relevant build signal is successful DT preprocessing and `dtbs` generation for i.MX93 targets.
- Runtime test signals include successful probe and functional I/O for UART, I2C, SPI, audio, storage, and media functions mapped through these pads.
- Because the file has no embedded assertions, hardware validation and board-specific smoke tests are the only realistic end-to-end verification.
