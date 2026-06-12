# Research: sources/linux/arch/s390/kernel/uv.c

## Purpose
- Centralizes Ultravisor initialization and protected-virtualization helpers for s390, covering secure-memory conversion/pinning, secret-store access, UV capability exposure, and firmware `sysfs` surfaces.

## Important APIs and Data Structures
- Boot-preserved globals `prot_virt_guest`, `prot_virt_host`, and `uv_info` summarize UV availability and queried capabilities.
- Memory APIs: `uv_pin_shared()`, `uv_destroy_folio()`, `uv_convert_from_secure*()`, `__make_folio_secure()`, `s390_wiggle_split_folio()`, and `arch_make_folio_accessible()`.
- Secret APIs: `uv_find_secret()` and `uv_retrieve_secret()`.
- Sysfs groups under `firmware/uv/` expose query fields, key hashes, and protected-virtualization booleans.

## Control Flow
- Early `setup_uv()` (outside this file) feeds initialization parameters into `uv_init()`, which issues `UVC_CMD_INIT_UV`.
- Secure-memory helpers translate folios/PTEs into physical addresses, issue UV calls, and use `PG_arch_1` plus reference freezing to mark and protect small folios during conversion.
- `s390_wiggle_split_folio()` is a preparatory helper for large or busy folios: it drains writeback/LRU state, tries `split_folio()`, and may trigger writeback on writable file-backed mappings before retrying.
- Sysfs init checks facility 158, creates `firmware/uv`, populates query files from `uv_info`, and conditionally adds key-hash files when the query-keys UV call is installed.
- Secret lookup iterates paged UV secret lists until it finds the requested ID or exhausts the store; retrieval maps UV return codes to errno values.

## Dependencies
- Ultravisor call ABI, s390 facility detection, folio/page/MM internals, writeback/pagecache helpers, firmware kobject infrastructure, and UV-specific structures from `<asm/uv.h>`.

## Integration Points
- KVM and protected-virtualization guests/hosts consume `uv_info`, secure-memory helpers, and secret APIs.
- Boot/setup code initializes the preserved host/guest flags and calls into UV setup before later memory-management stages rely on it.
- Firmware-visible state is exported to userspace via `sysfs` under `firmware/uv`.

## Risks
- Secure-memory transitions manipulate refcounts, folio flags, and UV state simultaneously; bugs can leak inaccessible pages, mis-mark secure state, or deadlock on busy folios.
- Secret-store handling assumes UV paging semantics and return-code contracts; unexpected firmware behavior degrades into `-EIO`/`-ENODEV`.
- Sysfs exposes low-level capability data that must remain aligned with the queried `uv_info` layout.

## Test/Build Signals
- Runtime signals include populated `firmware/uv/` trees on capable systems, successful secure-memory conversion/export operations, and working secret lookup/retrieval.
- Errors are surfaced through kernel logs during initialization and errno returns from exported helpers.
