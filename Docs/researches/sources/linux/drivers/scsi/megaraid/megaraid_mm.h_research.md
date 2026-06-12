# Research: sources/linux/drivers/scsi/megaraid/megaraid_mm.h

## Purpose

`megaraid_mm.h` is the private header for the common MegaRAID management module. It declares version/debug constants, includes the required kernel and MegaRAID ABI headers, and defines the deprecated old-style `mimd_t` ioctl packet that `megaraid_mm.c` still accepts and converts.

## Important APIs/Data Structures

- Version constants are `LSI_COMMON_MOD_VERSION` and `LSI_COMMON_MOD_EXT_VERSION`.
- `LSI_DBGLVL` maps generic logging to the module-local `dbglevel` variable.
- `MRAID_MM_INIT_BUFF_SIZE` sets the smallest management DMA buffer pool size to 4096 bytes.
- `mimd_t` is the old ioctl packet with input/output lengths, a union for firmware command addressing fields, an 18-byte mailbox status area, embedded `mraid_passthru_t`, and an optional data pointer with 32/64-bit padding.

## Control Flow

This header participates in ioctl handling rather than executing it:

1. `megaraid_mm.c` receives user ioctl data as `mimd_t`.
2. It extracts opcode, subopcode, adapter number, buffer pointer, and transfer lengths from `mimd_t::ui.fcs`.
3. It copies mailbox bytes and optional passthrough data into an internal `uioc_t`.
4. After low-level completion, it copies status/data back into the user `mimd_t`.

## Dependencies

- Includes kernel headers for spinlocks, file operations, user access, modules, PCI, lists, and misc devices.
- Includes `mbox_defs.h` for `mraid_passthru_t`.
- Includes `megaraid_ioctl.h` for shared ioctl constants, `uioc_t`, adapter registration types, and logging definitions.
- Uses `BITS_PER_LONG` to preserve 32-bit and 64-bit userspace layout differences.

## Integration Points

- `megaraid_mm.c` is the direct implementation consumer of `mimd_t`.
- Userspace management tools using the legacy MIMD ABI rely on this structure layout.
- The mailbox low-level driver sees only the converted `uioc_t`, but the source fields originate here.
- The module build path is controlled by `CONFIG_MEGARAID_MM` in `Kconfig.megaraid` and `Makefile`.

## Risks

- The structure is explicitly deprecated but still the only accepted ioctl packet in `megaraid_mm.c`; newer extended ioctl signatures are rejected.
- Pointer and padding fields differ by word size, making compat behavior sensitive to exact layout.
- `mimd_t::mbox` is a raw byte array, so command validation is deferred to conversion and low-level driver code.
- Transfer length fields must be checked carefully before attaching DMA buffers or copying user data.

## Test/Build Signals

- 32-bit and 64-bit compile checks should verify that the conditional pointer/padding branches remain valid.
- Runtime tests should issue old MIMD `0x80`, `0x81`, and `0x82` commands through `/dev/megadev0`.
- Driver-version, adapter-count, adapter-info, direct mailbox, and passthrough commands are the main behavioral signals.
- Capability checks should confirm non-admin users cannot open the misc device.
