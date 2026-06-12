# Research: sources/linux/arch/arm/mach-omap1/mcbsp.c

## Purpose
Shared OMAP1 McBSP device-registration layer. It describes register/IRQ/DMA resources for 15xx and 16xx McBSP instances and handles the DSP-domain clock enable sequencing needed for McBSP1 and McBSP3.

## Important APIs/Data Structures
- `omap15xx_mcbsp_res` and `omap16xx_mcbsp_res`: per-instance resource tables.
- `omap_mcbsp_platform_data` arrays for both SoC families.
- `omap1_mcbsp_ops`: request/free hooks that manage `api_ck` and `dsp_ck`.

## Control Flow
- `omap1_mcbsp_init()` selects the right resource set for the CPU family and calls `omap_mcbsp_register_board_cfg()`.
- Registration allocates one `platform_device` per McBSP, attaches resources and platform data, and publishes them as `omap-mcbsp.N`.
- When a DSP-domain McBSP is requested, the request hook enables `api_ck` and `dsp_ck`, asserts DSP peripheral-reset bits, and reference-counts shared use; the free hook unwinds that state.

## Dependencies
- Depends on `mux.h`, `soc.h`, `irqs.h`, and `iomap.h`.
- Uses the generic OMAP McBSP platform-data interface and the shared OMAP1 clock names `"api_ck"` and `"dsp_ck"`.

## Integration Points
- Publishes DMA request numbers that line up with the DMA slave-map knowledge in `dma.c`.
- Board and audio drivers later bind to the created `omap-mcbsp` devices.

## Risks
- DSP clock and reset sequencing are embedded in McBSP request/free, which is pragmatic but mixes audio serial-port use with DSP power management assumptions.
- Resource arrays are dense and positional; registration code multiplies by `res_count`, so structure changes must stay aligned.

## Test/Build Signals
- Build signal is successful `arch_initcall` registration and clock-name resolution.
- Runtime signals are creation of the expected McBSP devices and successful DMA/IRQ-backed operation without DSP-domain clock failures.
