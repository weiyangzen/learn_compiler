# Research: sources/linux/drivers/hwtracing/coresight/coresight-cti.h

## Purpose
This header defines CTI register offsets, trigger connection data structures, cached CTI configuration state, driver-private state, operation enums, and cross-file function prototypes for the CTI driver family.

## Important APIs and Data Structures
- Register macros cover CTI programming, integration-test, and management registers.
- `CTIINOUTEN_MAX` caps trigger enable register arrays at 32 signals.
- `struct cti_trig_grp` stores signal count, usage mask, and flexible signal type array.
- `struct cti_trig_con` represents a CTI connection to a CPU, CoreSight device, or named external device.
- `struct cti_device` stores trigger connections, CTM ID, CPU affinity, and sysfs groups.
- `struct cti_config` caches hardware limits, enable refcount, trigger-use masks, filters, channel programming, gate, appset, and ASIC control.
- `struct cti_drvdata` combines MMIO, CoreSight device, CTI model, spinlock, config, and global-list node.
- Enums define channel attach/detach, trigger direction, channel gate, and channel set/clear/pulse operations.

## Control Flow
The header has no executable flow. It defines the shared contract among CTI core, platform parsing, and sysfs files: platform code creates `cti_trig_con` entries, sysfs mutates `cti_config`, and core code writes the cached state to hardware during enable or write-through operations.

## Dependencies
It depends on Linux CoreSight public types, device/list/spinlock/sysfs types, and `coresight-priv.h`. It references firmware nodes and declares platform-data retrieval for CTI-specific topology parsing.

## Integration Points
`coresight-cti-core.c`, `coresight-cti-platform.c`, and `coresight-cti-sysfs.c` all include this header. CoreSight core sees CTI through the helper subtype and operations declared/implemented in the CTI core file, while sysfs and platform modules share these structures to avoid duplicating topology state.

## Risks
Flexible allocation of `cti_trig_grp` must match signal counts. The cached register arrays are sized by `CTIINOUTEN_MAX`, so hardware values above that are clipped by core code. `cti_is_active()` is a simple refcount check and assumes all enable/disable paths maintain `enable_req_count` correctly.

## Test and Build Signals
Compile-time validation includes cross-file use of all prototypes and structure fields. Runtime signals include coherent CTI sysfs display, correct hardware limits from `CORESIGHT_DEVID`, and successful helper enable/disable using the shared driver data.
