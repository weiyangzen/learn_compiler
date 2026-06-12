# Research: sources/linux/drivers/net/ethernet/qlogic/qlcnic/qlcnic_minidump.c

## Purpose
This file implements qlcnic firmware minidump collection for 82xx and 83xx adapters. It loads a firmware-provided dump template, validates it by checksum, caches template metadata in `struct qlcnic_fw_dump`, then interprets template entries to capture register, ROM, OCM, cache, queue, and memory regions into an in-memory dump buffer. For 83xx devices it can fall back to reading the template from flash and can adjust the capture mask for extended iSCSI dump capability.

## Important APIs and Data Structures
- `qlcnic_fw_cmd_get_minidump_temp()` obtains and validates the template header, using mailbox command `QLCNIC_CMD_TEMP_SIZE` and `QLCNIC_CMD_GET_TEMP_HDR` first, then 83xx flash reads as fallback.
- `qlcnic_dump_fw()` is the main capture entry point. It checks dump enablement, computes dump size from capability masks, allocates `fw_dump->data`, walks template entries, dispatches by opcode, and raises a `KOBJ_CHANGE` uevent with `FW_DUMP=<netdev>`.
- `qlcnic_83xx_get_minidump_template()` refreshes the template when absent or when firmware version increases, and handles extended iSCSI capability on QLE8830.
- Template entry structures include `struct qlcnic_dump_entry`, `struct qlcnic_common_entry_hdr`, and opcode-specific payload structures such as `__crb`, `__ctrl`, `__mem`, `__cache`, `__queue`, `__pollrd`, `__mux2`, and `__pollrdmwr`.
- `struct qlcnic_dump_operations` maps `enum qlcnic_minidump_opcode` values to handlers for 82xx and 83xx operation tables.

## Control Flow
Template acquisition starts by querying size and version, allocating `fw_dump->tmpl_hdr`, reading the template through firmware DMA or flash, verifying `qlcnic_temp_checksum()`, then calling the chip-specific cache helper. Dump capture rejects missing templates, disabled dump state, uncleared previous dumps, and zero computed dump size. It then fills system information fields, chooses the 82xx or 83xx operation table, and iterates `fw_dump->num_entries` from `fw_dump->offset`. Entries whose mask does not intersect the current capture mask are marked skipped. Otherwise the handler writes capture data into the current buffer region and `qlcnic_valid_dump_entry()` checks the returned size against `entry->hdr.cap_size`.

## Dependencies
The implementation depends on qlcnic hardware access and mailbox helpers declared through `qlcnic.h`, `qlcnic_hdr.h`, `qlcnic_83xx_hw.h`, and `qlcnic_hw.h`. It uses indirect CRB access, flash locking and flash read/write helpers, PCI DMA coherent allocation, `vzalloc`/`vfree`, endian conversions, sleeps for polling operations, and netdev/device logging. 83xx memory capture may use a PEX DMA scratch buffer stored in `fw_dump->dma_buffer`.

## Integration Points
The minidump state lives in `adapter->ahw->fw_dump`, so sysfs or other qlcnic paths can expose and clear captured dumps around this file's capture path. Template header helpers are chip-specific but are used through generic qlcnic wrappers such as `qlcnic_cache_tmpl_hdr_values()`, `qlcnic_get_cap_size()`, `qlcnic_set_saved_state()`, and `qlcnic_set_sys_info()`. The uevent emitted by `qlcnic_dump_fw()` is the handoff to user space that a dump is available.

## Risks
Template interpretation directly drives hardware reads and writes; malformed templates or opcode handling bugs can cause invalid register access, stuck polling, or incomplete dumps. `qlcnic_dump_ctrl()` may mutate adapter registers and saved-state fields while evaluating template control opcodes. Memory capture through test-agent or PEX DMA paths requires careful cleanup and size accounting. Capture refuses to overwrite uncleared dumps, so callers must coordinate dump lifecycle. Flash fallback is 83xx-only and guarded against 82xx, making chip detection correctness important.

## Test and Build Signals
Build coverage requires this file to compile with the qlcnic driver and both 82xx/83xx template structures. Useful runtime signals are successful template checksum validation, log messages for default capture mask and supported dump capability, successful `qlcnic_dump_fw()` allocation and uevent emission, and absence of "Timed out", "unknown entry opcode", or dump-size mismatch messages during forced firmware dump collection.
