# Research: sources/llvm-project/compiler-rt/lib/xray/xray_interface_internal.h

## Purpose

`xray_interface_internal.h` defines internal XRay sled-map structures, trampoline declarations, packed id helpers, and architecture patching contracts shared across runtime files.

## Important APIs and Data Structures

`XRaySledEntry` stores PC-relative sled and function addresses plus kind/version metadata. `XRayFunctionSledIndex` maps a function to a range of sleds. `XRayTrampolines` defaults to platform trampoline symbols. `XRaySledMap` describes one executable or DSO object. Constants split packed ids into 24 function bits and 8 object bits. Patch function declarations cover entry, exit, tail exit, custom event, and typed event sleds.

## Control Flow

The header itself has no runtime flow. Runtime initialization fills `XRaySledMap` instances, patching code unpacks ids and walks sleds, and architecture implementations rewrite machine code according to these declarations.

## Dependencies

It depends on sanitizer platform word size, the public XRay interface, and standard integer/utility headers. It declares assembler trampoline symbols supplied by `xray_trampoline_*` files.

## Integration Points

`xray_init.cpp`, `xray_dso_init.cpp`, `xray_interface.cpp`, and all listed architecture-specific patch files include this header.

## Risks

The binary layout of `XRaySledEntry` must match compiler-emitted sections for both 32-bit and 64-bit builds. Packed ids cap functions and objects. PC-relative address calculation must match linker output. Trampoline defaults are resolved per executable or DSO.

## Test and Build Signals

Signals include successful builds on 32-bit and 64-bit targets, tests for id pack/unpack, function address queries, DSO trampoline selection, and compiler/runtime agreement on sled section layout.
