# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_smn.h

## Purpose
This header defines SMN-space register addresses for AMD NBIO 7.0 hardware. It gives the AMDGPU driver symbolic names for PCIe control, PCIe performance counter, and PCIe receive NAK counter registers without embedding raw `0x1118....` addresses at call sites.

## Important APIs/Data Structures
- Include guard `_nbio_7_0_SMN_HEADER` prevents duplicate macro definitions.
- `smnCPM_CONTROL` and `smnPCIE_CNTL2` name NBIO/PCIe control registers.
- `smnPCIE_PERF_COUNT_CNTL` names the top-level PCIe performance counter control register.
- `smnPCIE_PERF_CNTL_*` macros name per-clock-domain performance event selector/control registers.
- `smnPCIE_PERF_COUNT0_*` and `smnPCIE_PERF_COUNT1_*` macros name the two hardware counter values associated with each event/control block.
- `smnPCIE_PERF_CNTL_EVENT0_PORT_SEL` and `smnPCIE_PERF_CNTL_EVENT1_PORT_SEL` select PCIe ports for performance events.
- `smnPCIE_RX_NUM_NAK` and `smnPCIE_RX_NUM_NAK_GENERATED` expose PCIe receive NAK telemetry registers.

## Control Flow
The file has no runtime control flow, functions, or data allocation. Its only behavior is preprocessor substitution: source files include the header, pass the selected `smn...` address macro to AMDGPU register access helpers, and the compiled code uses the literal SMN address. The logical grouping is sequential: broad PCIe/NBIO control registers first, then PCIe performance counter controls and counter pairs, then receive NAK counters.

## Dependencies
- The header has no direct `#include` dependencies.
- It depends on the AMDGPU register access layer understanding SMN addresses rather than MMIO register offsets.
- It is part of the generated AMD ASIC register-header family and is expected to be used alongside related NBIO 7.0 offset, default, and shift/mask headers when code also needs bit fields or non-SMN register metadata.

## Integration Points
- AMDGPU NBIO, PCIe, diagnostics, and performance-monitoring paths can include this header to read or program NBIO 7.0 PCIe registers through SMN access helpers.
- The `smnPCIE_PERF_*` names integrate with code that configures PCIe performance events, selects ports, and reads counter pairs across TX, master, and slave clock domains.
- The NAK counter macros provide integration points for PCIe link-health reporting or debug code that tracks received and generated NAK activity.
- The address naming convention aligns with neighboring `nbio_*_smn.h` headers, allowing ASIC-specific code to switch register maps by including the header for the target NBIO generation.

## Risks
- These constants are hardware contract values; an incorrect address can silently read or write the wrong SMN register and cause misleading diagnostics or unstable hardware programming.
- Several later TXCLK aliases intentionally share addresses with earlier master/slave counter groups (`TXCLK3` maps to the `0x1118021c` block and `TXCLK4` maps to the `0x11180228` block). Consumers must understand whether this reflects shared hardware blocks or alternate naming before assuming all macros refer to distinct registers.
- The header provides addresses only, not masks or field definitions. Callers that manipulate register fields must pair these macros with the correct shift/mask definitions or use already-validated helper code.
- Because this is a static macro map, compile success does not prove the addresses match a particular GPU revision; mismatches generally appear as hardware behavior or telemetry errors.

## Test/Build Signals
- There are no unit tests or self-tests in this header.
- Build validation is mainly compile-time: include guard correctness and macro availability are checked when AMDGPU code includes the file.
- Runtime validation comes indirectly from AMDGPU PCIe/NBIO bring-up, link-status diagnostics, and performance counter paths that access these SMN registers on NBIO 7.0 hardware.
- Neighboring register headers provide consistency signals: names, address ranges, and ASIC-generation suffixes should stay aligned with the broader AMD generated-register-header layout.
