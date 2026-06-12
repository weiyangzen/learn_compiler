# Research: sources/linux/include/soc/qcom/kryo-l2-accessors.h

## Purpose
This header declares low-level accessors for indirect Kryo L2 cache registers on Qualcomm SoCs. It provides a small interface for setting and reading implementation-specific 64-bit L2 registers.

## Important APIs/Data Structures
The API consists of `kryo_l2_set_indirect_reg(u64 reg, u64 val)` and `kryo_l2_get_indirect_reg(u64 reg)`. There are no structs or enums; the register selector and value are both 64-bit.

## Control Flow
Callers select an indirect L2 register by number/address, then read or write through the accessor. The synchronization, CPU affinity, and low-level instruction sequence are implemented outside this header.

## Dependencies
The header depends on the kernel `u64` type being visible to the includer. It contains only an include guard and no direct includes.

## Integration Points
It integrates with Qualcomm CPU/cache support code that needs Kryo-specific L2 controls, such as errata handling, performance tuning, or power-management setup.

## Risks
These are low-level CPU implementation registers. Incorrect register numbers or values can destabilize cache behavior or CPU operation. The header does not document locking or CPU-local execution requirements; callers must follow implementation constraints.

## Test/Build Signals
Build signals are consumers compiling and linking against the accessor definitions. Runtime signals are platform boot stability, successful cache configuration paths, and absence of CPU/cache faults after reads or writes.
