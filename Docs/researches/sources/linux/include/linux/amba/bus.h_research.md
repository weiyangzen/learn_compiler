# Research: sources/linux/include/linux/amba/bus.h

## Purpose
This header defines Linux AMBA bus support for ARM PrimeCell/CoreSight-like devices, including AMBA device/driver structures, ID helpers, registration APIs, and static device macros.

## Important APIs/Data Structures
It defines AMBA CID constants, CoreSight UCI data in `struct amba_cs_uci_id`, `struct amba_device`, `struct amba_driver`, `enum amba_vendor`, `amba_bustype`, conversion/get/set macros, driver registration macros, device allocation/add/register/unregister helpers, region request/release helpers, peripheral ID field extractors, and APB/AHB static device macros.

## Control Flow
AMBA devices are allocated or statically declared with resource, IRQ, peripheral ID, clock, and optional UCI data. Drivers register with an ID table and probe/remove callbacks. The bus code matches IDs, manages regions, and handles module or builtin driver registration. Disabled `CONFIG_ARM_AMBA` builds return `-EINVAL` or false for core registration checks.

## Dependencies
It depends on clock, device core, module/device ID tables, resources, DMA parameters, mutexes, regulators, errors, and `CONFIG_ARM_AMBA`.

## Integration Points
PrimeCell, CoreSight, PL011, PL08x, MMCI, KMI, and other AMBA-connected drivers use this bus contract.

## Risks
Peripheral ID and CID matching are hardware ABI-sensitive. Driver override strings are owned by the core. DMA mask selection differs for APB and AHB devices and affects DMA-capable drivers.

## Test/Build Signals
Signals include AMBA enabled/disabled builds, driver registration/probe, resource reservation, CoreSight UCI matching, and static APB/AHB device declarations.
