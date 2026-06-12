# Research: sources/linux/drivers/clk/spacemit/ccu_mix.h

## Purpose
This header defines the generic "mix" clock object for SpacemiT hardware and provides the macros that instantiate gates, muxes, dividers, fixed factors, and combined forms. It is the main declaration DSL used by the K1 and K3 topology files.

## Important APIs/Data Structures
`struct ccu_mix` embeds `struct ccu_common` plus `struct ccu_gate_config`, `struct ccu_factor_config`, `struct ccu_div_config`, and `struct ccu_mux_config`. The macro family includes `CCU_GATE_DEFINE`, `CCU_DIV_GATE_DEFINE`, `CCU_MUX_DIV_GATE_FC_DEFINE`, `CCU_MUX_FC_DEFINE`, and related initializers, while `CCU_PARENT_HW` and `CCU_PARENT_NAME` encode parent links for `clk_parent_data`.

## Control Flow
This header does not execute logic directly. Instead, each macro prepares a statically initialized `ccu_mix` object whose chosen ops table in `ccu_mix.c` determines whether runtime behavior includes gate toggling, parent reads, divider programming, or FC polling.

## Dependencies
The file depends on Linux clock-provider types and `ccu_common.h`. It also assumes the exported ops tables from `ccu_mix.c` are available at link time.

## Integration Points
SoC files use these macros to declare hundreds of clocks with consistent initialization patterns and with minimal handwritten boilerplate. `CCU_MIX_INITHW_PARENTS` and the FC-aware macros are the bridge between raw register metadata and the Linux common clock framework.

## Risks
The macros are compact but hide significant semantics, especially around whether gate bits are inverted and whether a rate or parent change must trigger an FC handshake. Because many parent lists are encoded as compound literals inside initializers, reviewers must verify that parent ordering still matches hardware mux encodings after any edit.

## Test/Build Signals
This header is validated indirectly by successful compilation of `ccu-k1.c` and `ccu-k3.c` and by correct runtime behavior of the generated clocks. Failures usually show up as compile errors in macro expansion or as misprogrammed rates and parent selections at runtime.
