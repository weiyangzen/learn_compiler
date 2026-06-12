# Research: sources/linux/drivers/clk/mediatek/clk-cpumux.h

## Purpose
This header is the narrow public interface for the shared MediaTek CPU mux helper. It allows SoC drivers to register or unregister groups of CPU-select clocks without exposing the implementation details from `clk-cpumux.c`.

## Important APIs/Data Structures
The important declarations are `mtk_clk_register_cpumuxes()` and `mtk_clk_unregister_cpumuxes()`. The forward declarations for `struct clk_hw_onecell_data`, `struct device_node`, and `struct mtk_composite` show that callers pass clock ID tables and device-tree-backed mux descriptions rather than opaque handles.

## Control Flow
There is no runtime logic in the header; its control role is compile-time coupling. A consumer includes this file, builds a `struct mtk_composite` array, and then hands that array to the implementation when its probe or early-init path runs.

## Dependencies
The header depends on the shared MediaTek clock model, especially the `mtk_composite` description type defined elsewhere. It intentionally keeps dependencies light by using forward declarations instead of pulling in full subsystem headers.

## Integration Points
`clk-mt2701.c` includes this header to register the CPU mux during `infracfg` setup, including an early `CLK_OF_DECLARE_DRIVER` path. Any future MediaTek clock file that needs the same helper would include this header rather than re-implementing the mux glue.

## Risks
Because this header exposes only signatures, mismatches between the documented expectations and the actual contents of `struct mtk_composite` are caught only by build errors or runtime misbehavior. It also does not encode ownership or locking assumptions, which must be understood from the implementation.

## Test/Build Signals
The main signal is whether SoC drivers compile cleanly against the declarations and link to the exported symbols. Successful call sites prove header/implementation consistency; unresolved symbols or type mismatches indicate an interface drift problem.
