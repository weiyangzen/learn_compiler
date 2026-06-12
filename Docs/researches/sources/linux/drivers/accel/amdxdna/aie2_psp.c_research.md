# Research: sources/linux/drivers/accel/amdxdna/aie2_psp.c

## Purpose
- Wraps the AMD Platform Security Processor bootstrap path that validates, starts, and stops NPU firmware images using PSP scratch and interrupt registers.

## Important APIs/Data Structures
- Core routines: `aie2m_psp_create()`, `aie2_psp_start()`, `aie2_psp_stop()`, `aie2_psp_waitmode_poll()`.
- Internal executor: `psp_exec()`.
- Main state: `struct psp_device` holding the DRM device, copied PSP register pointers, aligned firmware buffer, and physical firmware address.

## Control Flow
- `aie2m_psp_create()` allocates a `psp_device`, copies register mappings from the device-specific config, allocates an aligned firmware staging buffer, and copies firmware bytes into the PSP-visible region.
- `aie2_psp_start()` issues `PSP_VALIDATE` with the staged buffer address and size, then issues `PSP_START` with `PSP_START_COPY_FW`.
- `psp_exec()` writes the input registers, toggles the interrupt register, polls for `PSP_STATUS_READY`, and checks the response register for firmware errors.
- `aie2_psp_stop()` issues `PSP_RELEASE_TMR`; `aie2_psp_waitmode_poll()` separately polls the firmware waitmode bit.

## Dependencies
- Depends on PSP register indices and configuration from `aie2_pci.h`.
- Uses MMIO polling helpers, DRM-managed allocations, and raw physical addressing via `virt_to_phys()`.

## Integration Points
- Created during `aie2_init()` in `aie2_pci.c` and driven from the hardware start or stop sequence.
- Its success gates mailbox discovery and all later firmware runtime configuration.

## Risks
- PSP firmware loading relies on physical-address visibility and strict alignment; a buffer-layout mismatch would break bring-up before mailbox transport exists.
- Error reporting is coarse: PSP response codes collapse to `-EIO`, so diagnosing version or state problems likely requires external logs.

## Test/Build Signals
- Build signals: correct compilation against PSP register enums and managed-memory helpers.
- Runtime signals: successful firmware validation and start, plus a valid waitmode bit when firmware reaches the expected steady state.
