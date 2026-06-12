# Research: sources/llvm-project/libcxxabi/test/test_exception_address_alignment.pass.cpp

## Purpose
Checks that thrown exception object addresses meet expected alignment when observed through catch handlers.

## Important APIs/Data Structures
Throws aligned or representative exception objects, catches by reference, and inspects object addresses with integer alignment checks.

## Control Flow
The program throws test objects and verifies the address exposed to user code respects ABI alignment guarantees.

## Dependencies
Direct includes/imports: cstdint, cassert, __cxxabi_config.h, unwind.h. Lit annotations: UNSUPPORTED: no-exceptions; UNSUPPORTED: c++03. Part of the listed libcxxabi test slice and integrated through LLVM lit naming conventions such as `.pass.cpp`, `.compile.pass.cpp`, or `.pass.sh.s`.

## Integration Points
For libcxxabi, this file connects to the ABI test suite through lit discovery and to runtime/compiler ABI entry points through its includes and test scenario.

## Risks
Misaligned exception payloads can break user types with alignment-sensitive members even if allocation itself appears successful.

## Test/Build Signals
Requires exceptions; assertion failures point to exception header/payload layout problems.
