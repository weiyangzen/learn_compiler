# Research: sources/linux/arch/s390/kernel/sthyi.c

## Purpose
- Implements the s390 `STHYI` information interface, either by executing the facility directly or by emulating it from STSI and DIAG hypervisor data with a one-second cache.

## Important APIs and Data Structures
- Packed output sections `hdr_sctn`, `mac_sctn`, `par_sctn`, wrapped by `struct sthyi_sctns`, define the ABI-visible page returned to callers.
- `sthyi_fill(void *dst, u64 *rc)`: public helper that refreshes or reuses cached data and copies a complete result page to the caller.
- `SYSCALL_DEFINE4(s390_sthyi, ...)`: user-facing syscall gate restricted to `STHYI_FC_CP_IFL_CAP`.
- `fill_stsi()`, `fill_diag()`, and `diag204_get_data()`: collect machine, partition, and CPU-capacity data from firmware/hypervisor interfaces.

## Control Flow
- If facility 74 exists, `fill_dst()` zeroes the destination page and issues the real `STHYI` instruction, returning its condition code and R2+1 status.
- Otherwise emulation allocates DIAG 204 backing data, zeroes the page, fills the header, injects STSI manufacturer/LPAR identifiers, and augments it with DIAG-derived capacity/weight/count information.
- `sthyi_fill()` serializes access with `sthyi_mutex`, lazily allocates a cache page, refreshes it when expired, and falls back to stale cached data when DIAG returns `-EBUSY`.
- The syscall allocates a temporary page, calls `sthyi_fill()`, copies the status code to userspace if requested, then copies the page payload.

## Dependencies
- Firmware/hypervisor interfaces: STSI, DIAG 204, DIAG 224, optional real STHYI instruction, and facility detection.
- Memory allocation helpers (`get_zeroed_page`, `vmalloc`) plus s390 EBCDIC/system-info conversion helpers.

## Integration Points
- Exports `sthyi_fill()` for in-kernel consumers that want the synthesized page without going through the syscall.
- Shares system-information inputs with `sysinfo.c` and CPU-capacity/topology concepts used elsewhere in the s390 port.

## Risks
- The emulation path is format-sensitive: wrong validity bits, scaling, or partition interpretation would produce guest-visible ABI breakage.
- DIAG data can be expensive and busy-prone; the cache limits overhead but also means callers may observe slightly stale data.
- The syscall accepts only one function code and page-sized buffer semantics, so callers must match the ABI precisely.

## Test/Build Signals
- Functional signals include successful `s390_sthyi` syscall returns, stable one-page outputs, and correct handling of facility-present versus emulated systems.
- Error-path behavior is visible through `-EOPNOTSUPP`, `-ENOMEM`, `-EFAULT`, and emulated busy/cache reuse semantics.
