# Research: sources/linux/drivers/fpga/dfl-afu-main.c

## Purpose
- Implements the DFL Accelerated Function Unit port driver.
- Provides character-device operations, AFU port reset/enable control, MMIO region exposure, DMA mapping ioctls, sysfs attributes, and subfeature dispatch.

## Important APIs/Data Structures
- `struct dfl_afu` private data is installed on feature-device data and owns MMIO and DMA region collections.
- `port_feature_drvs` registers header, AFU, error, STP, and UINT subfeature handlers.
- `afu_fops` exposes `.open`, `.release`, `.unlocked_ioctl`, and `.mmap`.
- `afu_port_ops` publishes DFL port operations for FME bridge code, including port ID lookup and enable/disable.
- Sysfs groups expose port header attributes, AFU GUID, and optional error attributes.

## Control Flow
- Module init registers AFU port ops, then registers the platform driver for `dfl-port`.
- Probe allocates AFU private state, initializes MMIO/DMA regions, initializes feature drivers, and registers device file operations.
- Open begins DFL feature-device use with optional exclusive mode; release ends use, clears IRQ triggers, resets the port, and destroys DMA mappings when the last user closes.
- Ioctls return API version, region/port info, map/unmap DMA buffers, reset the port, configure interrupts, and delegate unknown commands to subfeatures.
- `mmap` validates a shared mapping against registered MMIO regions, permissions, and physical address range, then maps it non-cached.
- Port reset toggles soft reset and polls hardware acknowledge bits while maintaining `disable_count`.

## Dependencies
- Depends on DFL core data structures and helpers, FPGA DFL UAPI, AFU region/DMA/error helper files, MMIO accessors, mutexes, file operations, and VM remapping.
- Uses feature IDs and register definitions from `dfl.h`.

## Integration Points
- Userspace accesses AFUs through DFL port character devices and UAPI ioctls.
- FME bridge code uses registered `dfl_fpga_port_ops` to enable or disable a port during partial reconfiguration.
- AFU, STP, error, and interrupt private features are discovered by the DFL framework and initialized here.

## Risks
- Port reset can occur on release or ioctl while AFU work is active; userspace must coordinate functional recovery.
- `disable_count` nesting is central to reset correctness and is shared with FME bridge operations.
- `mmap` exposes device MMIO directly; region flags and offset/size validation are security-critical.
- DMA mappings are pinned and persistent until unmap or final release, so leaks can consume locked memory.

## Test/Build Signals
- Build requires `CONFIG_FPGA_DFL_AFU`.
- Runtime checks include open/exclusive-open semantics, port reset ioctl, region-info ioctl, MMIO mmap permissions, DMA map/unmap lifecycle, sysfs AFU ID reads, and cleanup on final close.
