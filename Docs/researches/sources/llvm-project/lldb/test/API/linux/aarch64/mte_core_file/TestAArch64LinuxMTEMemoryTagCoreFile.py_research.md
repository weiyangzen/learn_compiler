# Research: sources/llvm-project/lldb/test/API/linux/aarch64/mte_core_file/TestAArch64LinuxMTEMemoryTagCoreFile.py

## Purpose

This LLDB API test suite validates AArch64 Memory Tagging Extension (MTE) behavior when debugging Linux core files. It checks memory-region tagging metadata, read-only tag writes, tag reads over packed tag data, no-MTE error paths, fault reason reporting, `mte_ctrl` register decoding, and malformed tag-segment handling.

## Important APIs/Data Structures

`AArch64LinuxMTEMemoryTagCoreFileTestCase` derives from `TestBase` and sets `NO_DEBUG_INFO_TESTCASE = True`. Constants `MTE_BUF_ADDR` and `BUF_ADDR` identify tagged and untagged mappings in the core file. The suite uses `target create --core`, `memory region`, `memory tag read`, `memory tag write`, `bt`, `register read mte_ctrl`, `register info mte_ctrl`, and regex-based `self.expect` checks.

## Control Flow

Each test opens one of the fixed core files: `core.mte`, `core.nomte`, or `core.mte.notags`. The memory-region test scans all regions and verifies only the MTE buffer is tagged. The write test asserts core files reject tag writes. The read test exercises validation and many aligned/unaligned ranges, accounting for two tags packed per byte. Additional tests assert no-MTE command errors, MTE sync fault text, `mte_ctrl` raw and decoded values, and a tag segment that marks memory tagged but lacks tag data.

## Dependencies

The tests depend on LLDB AArch64 target support, checked-in core files with known address layouts, core-file note/segment parsing for MTE metadata, and XML support for optional register field decoding. They do not require live MTE hardware because they operate on core files.

## Integration Points

This file pairs with `main.c`, which documents how the core files are generated. It integrates LLDB's process-core plugin, memory-region subsystem, memory-tag command implementation, stop-reason reporting, and AArch64 register-description handling.

## Risks

The tests are sensitive to fixed core-file addresses and exact diagnostic text. Tag packing and range alignment are subtle, so off-by-one granule handling can regress. Some comments mention core-file signal-address limitations, while the expected string includes a fault address, making future core format changes a possible source of mismatch.

## Test and Build Signals

Passing signals include one tagged memory region in `core.mte`, tag writes failing with the core read-only error, tag reads producing expected incrementing tags and mismatch markers, no-MTE cores reporting unsupported tagging, backtrace reporting a sync tag-check fault, and `mte_ctrl = 0x000000000007fffb` with optional field names.
