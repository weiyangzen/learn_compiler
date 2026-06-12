# Research: sources/linux/drivers/thunderbolt/nvm.c

## Purpose

`nvm.c` provides common NVM firmware image support for Thunderbolt/USB4 routers and retimers. It handles vendor-specific version parsing, image validation, optional header writes, NVMem device registration, staged image buffering, and generic block read/write helpers for flash-like devices.

## Important APIs and Data Structures

- Vendor dispatch structures: `struct tb_nvm_vendor_ops` and `struct tb_nvm_vendor`.
- Public allocation and lifecycle: `tb_nvm_alloc()`, `tb_nvm_free()`, and `tb_nvm_exit()`.
- Version/validation/write support: `tb_nvm_read_version()`, `tb_nvm_validate()`, and `tb_nvm_write_headers()`.
- NVMem integration: `tb_nvm_add_active()`, `tb_nvm_add_non_active()`, and `tb_nvm_write_buf()`.
- Generic flash access helpers: `tb_nvm_read_data()` and `tb_nvm_write_data()`.
- Vendor implementations cover Intel switch NVM, ASMedia switch NVM, and Intel retimer NVM.

## Control Flow

`tb_nvm_alloc()` inspects whether the owning device is a switch or retimer, matches its vendor ID against the relevant support table, allocates `struct tb_nvm`, assigns a unique ID with `ida_alloc()`, and stores vendor ops. `tb_nvm_read_version()` invokes vendor-specific reads to populate major/minor version and active image size.

For updates, NVMem writes call `tb_nvm_write_buf()` to lazily allocate a 1 MiB staging buffer and copy data at the requested offset. Later, switch or retimer sysfs authentication paths call `tb_nvm_validate()`, which performs common size checks and then optional vendor validation. Intel validation parses the FARB/header pointer, checks 4 KiB alignment, validates digital-section bounds, verifies device ID when applicable, and adjusts `buf_data_start`/`buf_data_size` so only the payload is written. `tb_nvm_write_headers()` writes Intel CSS headers for older switch generations before payload write.

The generic read/write helpers split unaligned byte ranges into 16-dword transfers, apply retry policy, and copy to or from caller buffers.

## Dependencies

- Linux IDA, slab, vmalloc, NVMem provider callback types, and size macros.
- `tb.h` for `struct tb_nvm`, switch/retimer conversion helpers, DMA port helpers, and NVM access callbacks.
- Switch and retimer implementations provide concrete `reg_read`, `reg_write`, `read_block`, and `write_block` functions.

## Integration Points

- `switch.c` uses this file for router NVM initialization, sysfs NVMem registration, image staging, validation, and authentication.
- `retimer.c` uses the same helpers for retimer NVM version exposure and update flows.
- NVMem devices named `nvm_active` and `nvm_non_active` expose active firmware and staging/update interfaces to userspace.
- Vendor ops keep device-specific image interpretation out of sysfs and sideband/DMA transport code.

## Risks

- Image parsing directly reads little-endian fields from the staged buffer; malformed or too-small images must be rejected before any offset is trusted.
- `tb_nvm_write_buf()` updates `buf_data_size` to `offset + bytes` for each write, so sparse or out-of-order NVMem writes rely on userspace writing a coherent full image.
- Generic write helper copies `nbytes` from `buf` while `nbytes` includes alignment offset; callers must provide ranges that work with the block protocol.
- Unknown vendors return `-EOPNOTSUPP`, disabling upgrades even if basic reads might work.
- Active/non-active NVMem callbacks must handle locking because they are invoked by the NVMem core.

## Test and Build Signals

- Build must resolve NVMem provider symbols and Thunderbolt switch/retimer conversion helpers.
- Runtime signals include presence of `nvm_active`, `nvm_non_active`, `nvm_version`, and `nvm_authenticate` sysfs/NVMem nodes when supported.
- Validation should reject wrong device IDs, bad header alignment, undersized images, and oversized images.
- Read/write helpers should be exercised with unaligned offsets, multi-block reads, timeout retries, and device removal errors.
