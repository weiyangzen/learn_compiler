# Research: sources/gcc/libgo/go/runtime/testdata/testprogcgo/bigstack1_windows.c

## Purpose
This file provides a Windows-specific cgo shim for calling back into Go with a large-stack test path. The comment explains it must be linked into `testprogcgo` separately from the DLL built from `bigstack_windows.c`.

## Important APIs/Data Structures
- Includes `_cgo_export.h`.
- Defines `CallGoBigStack1(char* p)`, which invokes exported Go function `goBigStack1`.

No custom structs are defined.

## Control Flow
The wrapper takes a pointer and forwards it directly to `goBigStack1`. All meaningful stack behavior is on the Go side or in the companion `bigstack_windows.c` helper.

## Dependencies
- `_cgo_export.h` for the generated declaration of `goBigStack1`.
- Windows-specific surrounding tests, implied by filename and companion source.

## Integration Points
- Connects the Windows large-stack helper thread created in companion code to Go logic that validates callback behavior.
- Exists as a separate translation unit because one test path links C directly into the Go program while another uses a DLL.

## Risks
- Symbol/export mismatches are the main failure mode.
- The pointer argument is opaque at the C layer, so memory safety depends on the paired Go test honoring the expected buffer lifetime and size.

## Test/Build Signals
- The comment explicitly documents dual use with `TestBigStackCallbackCgo` and DLL-based testing.
- Windows-only naming and cgo export dependency signal it is specialized fixture code for callback/stack-growth tests.
