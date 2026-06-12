# Research: sources/llvm-project/lldb/test/API/pointer-nonaddressable-bits/extra_symbols.json

## Purpose

This JSON file is an LLDB synthetic symbol-file template for the pointer metadata stripping test. The Python test fills in the current target triple and UUID, then adds the JSON as an extra module description.

## Important APIs and Data Structures

Important fields are `triple`, `uuid`, `type`, `sections`, and `symbols`. It defines named records `__DATA`, `myglobal_json`. with high-bit address values used as nonaddressable pointer metadata.

## Control Flow

The test copies this template, patches `triple` and `uuid` from the live target module, writes it to the build directory, and runs `target module add` so LLDB imports the extra data symbol.

## Dependencies

It depends on LLDB support for JSON symbol files, the test target UUID matching the patched value, and AArch64 pointer-top-byte stripping behavior.

## Integration Points

It integrates with `TestArmPointerMetadataStripping.py`, which evaluates expressions involving `myglobal_json` after the module-add command.

## Risks

If the address no longer carries metadata in the expected high bits, or if the UUID/triple patching is wrong, LLDB may reject the symbol file or fail to test pointer stripping.

## Test and Build Signals

The build signal is that the generated JSON can be loaded by `target module add`. The runtime signal is expression evaluation returning zero high bits for the imported symbol address.
