# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_common_interface.inc

## Purpose
This include is the master list of exported sanitizer-common interface symbols. It gives the build system and runtime a single authoritative inventory for declaration, export, import, and weak-alias generation.

## Important APIs/Data Structures
The file is a flat sequence of `INTERFACE_FUNCTION(...)` and `INTERFACE_WEAK_FUNCTION(...)` entries covering crash-state hooks, container-annotation helpers, reporting callbacks, stack symbolization, allocator queries/hooks, and internal memintrinsic entry points. Windows-only function-override hooks are appended under `#if SANITIZER_WINDOWS`.

## Control Flow
There is no runtime control flow here. The includer defines what `INTERFACE_FUNCTION` means in the current context, and macro expansion turns the symbol list into declarations, exports, or registration code.

## Dependencies
The only hard dependency is on the includer's macro definitions and the `SANITIZER_WINDOWS` platform macro. The actual symbol bodies live elsewhere.

## Integration Points
This list is reused by internal interface headers, thunk objects, and export-generation code so that all of those paths stay aligned on the same set of public sanitizer-common entry points.

## Risks
The main risk is list drift: if a runtime adds or removes a symbol without updating this file, consumers can compile with a stale view of the public interface. Because the file is macro-driven, mistakes show up indirectly as missing declarations or missing exports.

## Test/Build Signals
This file is effectively compile-time metadata. Successful builds of interface headers, export tables, and Windows thunk objects are the practical validation signal.
