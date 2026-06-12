# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_common_interface.inc

## Purpose
This include file is the common sanitizer exported-interface manifest. It lists public and weak symbols that sanitizer runtimes expose or register for interception/export handling.

## Important APIs/data structures
The file consists of `INTERFACE_FUNCTION` and `INTERFACE_WEAK_FUNCTION` macro invocations. Listed groups include report configuration, contiguous-container annotation APIs, weak print/report hooks, weak string comparison hooks, symbolization APIs, allocator introspection APIs, internal memintrinsic exports, and Windows-specific override/weak registration APIs.

## Control flow
There is no runtime control flow in the file. The including build context defines the interface macros to generate exports, thunk registration, weak aliases, or symbol lists.

## Dependencies
The only conditional dependency is `SANITIZER_WINDOWS` for Windows override functions. All semantic behavior depends on the including file's definitions of `INTERFACE_FUNCTION` and `INTERFACE_WEAK_FUNCTION`.

## Integration points
Sanitizer runtimes and platform thunks include this file to keep exported symbol lists consistent across shared libraries, static runtimes, and weak-function handling.

## Risks
Because this is a manifest, omissions break ABI visibility even if implementations exist elsewhere. Adding a function with the wrong strong/weak macro can change override behavior or cause duplicate symbol problems.

## Test/build signals
Signals include successful runtime linking on all supported platforms, exported symbol checks, Windows thunk builds, and tests that user-provided weak hooks override sanitizer defaults.
