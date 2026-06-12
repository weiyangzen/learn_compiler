# Research: sources/llvm-project/lldb/test/API/macosx/version_zero/libDylib.dylib.yaml

## Purpose

This YAML file is a yaml2obj fixture describing a synthetic Mach-O object used by an LLDB API test. It encodes object-file metadata in text form so the test can reproduce exact sections, symbols, and load-command behavior without relying on a platform linker.

## Important APIs and Data Structures

Important data structures are the YAML object header, section/program-load records, and symbol table entries. Named entities include `__TEXT`, `__text`, `__unwind_info`, `__LINKEDIT`, `24`, `''`, `_func`.

## Control Flow

`yaml2obj` consumes the document and emits a dylib-shaped Mach-O image. LLDB then parses load commands such as `LC_SEGMENT_64`, `LC_SEGMENT_64`, `LC_ID_DYLIB`, `LC_DYLD_INFO_ONLY`, `LC_SYMTAB`, `LC_DYSYMTAB`, `LC_UUID`, `LC_BUILD_VERSION`, and 4 more; and uses the encoded segments, sections, dylib id, and symbol table as debugger input.

## Dependencies

It depends on LLVM yaml2obj schema support for the encoded object format and on LLDB object-file parsers interpreting the emitted binary exactly as described.

## Integration Points

The adjacent Python tests build or locate this YAML-generated binary and then exercise module, symbol, address, or debugger APIs against its deterministic metadata.

## Risks

These fixtures are intentionally low-level. Small changes to addresses, section indexes, load-command sizes, or symbol attributes can invalidate the regression scenario or make the emitted object unparsable.

## Test and Build Signals

A useful build signal is successful yaml2obj materialization. Runtime signals are LLDB loading the object without parser errors and the paired test observing the expected symbol/address behavior.
