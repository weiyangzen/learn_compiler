# Research: sources/llvm-project/libunwind/test/eh_frame_fde_pc_range.pass.cpp

## Purpose

This test verifies that `_Unwind_Find_FDE` can find an FDE for the beginning of a function when `.eh_frame_hdr` lookup is disabled and libunwind performs a linear `.eh_frame` search.

## Important APIs and Data Structures

It uses `_Unwind_Find_FDE`, `struct dwarf_eh_bases`, function pointers for `f`, and lit commands involving `objcopy`, `dd`, and `.eh_frame_hdr` mutation.

## Control Flow

Lit builds the executable, dumps `.eh_frame_hdr`, overwrites bytes to mark lookup data as `DW_EH_PE_omit`, updates the executable, and runs it. Function `f` queries FDEs for the return address, the function start, and one byte after the start, then asserts all are non-null and the start/start-plus-one FDEs match.

## Dependencies

The test requires x86_64, `objcopy`, non-Windows, and non-Apple. It is expected-fail under MSAN. It depends on ELF `.eh_frame_hdr` layout and libunwind's fallback FDE search.

## Integration Points

It targets EH-frame discovery used by DWARF unwinding and dynamic FDE lookup.

## Risks

The binary patch assumes stable `.eh_frame_hdr` encoding. Function layout assumptions can be affected by unusual compiler/linker behavior. Tool availability is required.

## Test and Build Signals

Passing means all FDE assertions hold after header mutation. Failures indicate linear search range handling issues or object-patching problems.
