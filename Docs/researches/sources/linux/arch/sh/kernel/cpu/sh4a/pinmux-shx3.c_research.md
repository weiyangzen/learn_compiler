# Research: sources/linux/arch/sh/kernel/cpu/sh4a/pinmux-shx3.c

## Purpose
Hooks the prototype SH-X3 pin function controller block into the generic SH PFC framework.

## Important APIs/Data Structures
- `shx3_pfc_resources[]` exports the small PFC range `0xffc70000-0xffc7001f`.
- `plat_pinmux_setup()` registers that range under the `"pfc-shx3"` controller name.

## Control Flow
`arch_initcall(plat_pinmux_setup)` runs once during architecture initialization and hands the static resource list to `sh_pfc_register()`.

## Dependencies
Relies on the shared PFC interface in `<cpu/pfc.h>` and generic IO resource support.

## Integration Points
Bridges early SH-X3 setup with the external PFC implementation, enabling later pinmux-aware drivers to rely on a registered controller.

## Risks
The register window is extremely small and prototype-oriented, so any change in SH-X3 pin-controller layout would require a matching update here. There is no fallback if registration fails.

## Test/Build Signals
Build signal is successful SH-X3 PFC linkage. Runtime signal is clean controller registration and downstream mux consumers working as expected.
