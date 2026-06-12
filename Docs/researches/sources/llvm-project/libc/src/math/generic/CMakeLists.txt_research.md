# Research: sources/llvm-project/libc/src/math/generic/CMakeLists.txt

## Purpose
This CMake file registers generic LLVM libc math entrypoint objects. In the listed portion it defines 493 `add_entrypoint_object` blocks, including `canonicalize`, `canonicalizef`, `canonicalizef16`, `canonicalizef128`, `canonicalizel`, `canonicalizebf16`, `iscanonical`, `iscanonicalf`, `iscanonicall`, `iscanonicalf16`, `iscanonicalf128`, `iscanonicalbf16`, and 481 more.

## Important APIs/Data Structures
- `add_entrypoint_object(...)` is the central build macro used to bind a logical math entrypoint name to source files, public headers, and dependency targets.
- Each block uses structured fields such as `SRCS`, `HDRS`, and `DEPENDS`.
- The file encodes build graph data rather than runtime C++ data structures.

## Control Flow
CMake processes the file top to bottom. For each `add_entrypoint_object` block, it records the entrypoint name, the source implementation, exported header, and dependency targets before moving to the next block.

## Dependencies
- The listed blocks declare 525 dependency target references through `DEPENDS`.
- Entries without detected `DEPENDS`: `iscanonical`, `iscanonicalf`, `iscanonicall`, `issignaling`, `issignalingf`, `issignalingl`.
- Entries without detected `HDRS`: none in the parsed list.

## Integration Points
This file connects generic math `.cpp` implementations and `../*.h` headers to libc's entrypoint-object build machinery. It is the integration surface that lets higher-level libc target lists choose these generic implementations.

## Risks
Incorrect source/header pairing can build the wrong symbol or silently omit a public declaration from an entrypoint. Missing or stale dependency targets can surface as CMake configuration failures, compile failures, or link errors when support math helpers are not available.

## Test/Build Signals
Important signals are CMake configuration success, successful generation of all listed entrypoint object targets, and downstream math tests that link the generic entrypoints selected from this file.
