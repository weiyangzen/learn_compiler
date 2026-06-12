# Research: sources/linux/drivers/pci/hotplug/cpqphp_nvram.c

## Purpose

This file optionally persists and restores Compaq hotplug resource-table state through a Compaq BIOS environment variable named `CQTHPS`. It uses a ROM INT 15h entry point to read old hotplug resources from NVRAM during initialization and to store updated free-resource lists at module unload.

## Important APIs/Data Structures

- Public APIs are `compaq_nvram_init()`, `compaq_nvram_load()`, and `compaq_nvram_store()`.
- `evbuffer[1024]`, `evbuffer_length`, and `evbuffer_init` hold the serialized environment-variable payload.
- `compaq_int15_entry_point` is derived from `ROM_INT15_PHY_ADDR` and the mapped ROM base.
- `access_EV()` serializes BIOS calls with `int15_lock` and issues inline assembly to call the firmware entry point with `READ_EV` or `WRITE_EV`.
- Serialized headers `ev_hrt_header` and `ev_hrt_ctrl` describe saved controller identity and counts of memory, prefetchable memory, I/O, and bus resources.

## Control Flow

`compaq_nvram_init()` stores the INT 15h entry pointer when a ROM mapping is available. The first `compaq_nvram_load()` call reads `CQTHPS` into `evbuffer` after verifying the ROM OEM string is `COMPAQ`, then writes `0xff` back to invalidate stale firmware state because the driver now owns resource tracking.

Load validates the serialized version against controller `push_flag`, scans controller records until bus/device/function match the current controller, bounds-checks against `evbuffer_length`, allocates `pci_resource` nodes for each saved resource range, links them into the controller free lists, and sorts/combines the resulting lists.

`compaq_nvram_store()` runs only if the buffer was initialized. It serializes each controller in `cpqhp_ctrl_list`, writing controller identity followed by resource ranges from the controller free lists, backfills per-type counts, stores the controller count, and writes the buffer through the firmware environment-variable call.

## Dependencies

- Compaq driver state, resource list definitions, logging, and sort/combine helper from `cpqphp.h`.
- Public conditional declaration from `cpqphp_nvram.h`.
- Mapped ROM memory supplied by `cpqphp_core.c`.
- x86-style firmware calling convention for the Compaq INT 15h environment-variable interface.

## Integration Points

- `cpqphp_core.c` calls `compaq_nvram_init()` after ROM mapping and `compaq_nvram_store()` during unload.
- `cpqphp_pci.c` calls `compaq_nvram_load()` from `cpqhp_find_available_resources()` before consuming the ROM `$HRT` table.
- Resource lists restored here are the same lists consumed by `cpqphp_ctrl.c` for future hot-add allocation.

## Risks

- Inline assembly and firmware calls are architecture- and firmware-specific; failures are reported only as firmware return codes or `-ENODEV`.
- The serialized format uses a fixed 1024-byte buffer; `add_byte()` and `add_dword()` guard space, but large controller/resource sets may fail to persist.
- The code casts unaligned bytes in `evbuffer` to `u32 *` and firmware layout structures, so alignment and endianness assumptions matter.
- Loading partially allocates lists and returns on bounds errors; callers rely on later cleanup to reclaim partial state.
- `store_HRT()` dereferences `ctrl` for version generation before checking that `cpqhp_ctrl_list` is non-NULL.

## Test/Build Signals

- Build signal: the real implementation is compiled only when `CONFIG_HOTPLUG_PCI_COMPAQ_NVRAM` is enabled; otherwise inline stubs from the header replace it.
- Firmware signal: `check_for_compaq_ROM()` must recognize the ROM OEM string before reads or writes succeed.
- Load signal: successful restore should populate controller free resource lists before `$HRT` parsing adds more resources.
- Store signal: module unload after resource changes should issue a `WRITE_EV` of nonzero serialized length.
- Failure signal: `msg_unable_to_save` indicates NVRAM persistence failed and resource information may be lost until reboot.
