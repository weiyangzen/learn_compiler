# Research: sources/linux/drivers/net/wireless/ath/wil6210/wil_crash_dump.c

## Purpose

`wil_crash_dump.c` builds firmware crash dumps for wil6210. It computes the host-address span of firmware/ucode mappings marked for crash dump, copies those device memory ranges from BAR/CSR into a contiguous host buffer, and publishes the dump through Linux devcoredump.

## Important APIs and Data Structures

- `wil_fw_get_crash_dump_bounds()` walks `fw_mapping[]`, filters entries with `crash_dump`, and returns total dump size plus the minimum host address.
- `wil_fw_copy_crash_dump()` validates output size, serializes device memory access with `wil->mem_lock`, rejects suspend/suspended state, copies each selected mapped range with `wil_memcpy_fromio_32()`, and preserves original host-address offsets inside the dump buffer.
- `wil_fw_core_dump()` allocates the dump buffer with `vzalloc()`, fills it via `wil_fw_copy_crash_dump()`, and submits it using `dev_coredumpv()`.
- Key structures are `struct wil6210_priv` and `struct fw_map`, both from `wil6210.h`.

## Control Flow

Crash dump generation starts by calculating bounds. The first firmware mapping initializes `host_min`/`host_max`; subsequent `crash_dump` mappings can expand the span. Copying then checks that the caller-provided buffer is large enough, takes `mem_lock` for write, blocks copying during suspend/suspended states, and iterates all crash-dump mappings. For each mapping, it converts the firmware host address with `HOSTADDR(map->host)`, computes a destination offset relative to `host_min`, and copies the mapped byte range.

`wil_fw_core_dump()` is a convenience wrapper for kernel coredump publication. It allocates exactly the computed span, delegates copying, frees on failure, and otherwise transfers buffer ownership to devcoredump.

## Dependencies

The file includes `wil6210.h` and `<linux/devcoredump.h>`. It depends on `fw_mapping[]`, `ARRAY_SIZE()`, `HOSTADDR()`, `wil->csr`, `wil->mem_lock`, suspend status bits, logging helpers, `wil_memcpy_fromio_32()`, `wil_to_dev()`, `vzalloc()`, `vfree()`, and `dev_coredumpv()`.

## Integration Points

- Firmware recovery or platform crash handling can call `wil_fw_core_dump()` or `wil_fw_copy_crash_dump()`.
- `wil_platform_rops.ramdump` in `wil_platform.h` is the platform-facing counterpart that may request or store crash dump data.
- Firmware mapping definitions populated elsewhere must mark `crash_dump` accurately for this file to include the right sections.
- Power-management code interacts indirectly through `wil_status_suspending` and `wil_status_suspended`.

## Risks

- Bound calculation initializes from `fw_mapping[0]` even if it is not marked `crash_dump`; if the first dumpable section is elsewhere, the allocated span may include gaps or a wider range than expected.
- Address arithmetic assumes `map->to >= map->from` and no overflow in `map->host + length`.
- Copying is blocked during suspend/suspended state but other reset/recovery states depend on `mem_lock` correctness.
- The function preserves sparse offsets in one contiguous buffer, so consumers need to understand that gaps may be zero-filled rather than packed sections.

## Test and Build Signals

- Build requires `CONFIG_DEV_COREDUMP` support paths and `wil6210.h` firmware mapping declarations.
- Unit-style tests can mock `fw_mapping[]` to verify bounds, offsets, skipped mappings, too-small buffers, and no `out_dump_size` handling.
- Runtime validation should trigger a firmware crash/recovery path and confirm a devcoredump object appears with the expected size and copied sections.
- Suspend tests should verify `wil_fw_copy_crash_dump()` returns `-EBUSY` while suspend or suspended bits are set.
