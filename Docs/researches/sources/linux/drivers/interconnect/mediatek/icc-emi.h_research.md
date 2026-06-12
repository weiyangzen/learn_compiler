# Research: sources/linux/drivers/interconnect/mediatek/icc-emi.h

## Purpose
`icc-emi.h` defines the descriptor structures and shared probe/remove prototypes for MediaTek DVFSRC EMI interconnect drivers.

## Important APIs/Data Structures
`struct mtk_icc_node` names a node, defines its endpoint type, ID, mutable aggregate fields `sum_avg` and `max_peak`, and a flexible link array. `struct mtk_icc_desc` points to a table of node pointers plus a node count. It declares `mtk_emi_icc_probe()` and `mtk_emi_icc_remove()`.

## Control Flow
The header itself has no runtime flow. SoC files statically initialize `mtk_icc_node` instances and indexed pointer arrays, which `icc-emi.c` consumes during probe to instantiate core nodes and links.

## Dependencies
It relies on kernel counted flexible arrays and forward declarations from included source context; `struct platform_device` is used in function prototypes.

## Integration Points
All listed MediaTek SoC files include this header. The common implementation reads `ep` values to decide which DVFSRC command to send.

## Risks
Endpoint type is an integer with semantic values enforced only in `icc-emi.c`, so descriptor mistakes become runtime errors. Aggregate fields in static descriptors are mutable provider state and need care if descriptors are reused.

## Test/Build Signals
Compilation validates structure initializers in the SoC files. Runtime interconnect debugfs output can reveal node names and links derived from these descriptors.
