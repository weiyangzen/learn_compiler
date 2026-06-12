# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/clang_llvm_roundtrip/callsite-crash.cpp

## Purpose
Regression test for AArch64 Fuchsia DWARF call-site emission on a virtual call that previously crashed.

## Important APIs/Data Structures
Defines `Base` with virtual `foo`, global pointer `B`, and `bar` calling `B->foo()`.

## Control Flow
Clang compiles the source for `aarch64-unknown-fuchsia` with `-g -O1 -gdwarf-4`; `llvm-dwarfdump` checks the compile unit, `bar`, and GNU call-site attributes.

## Dependencies
Depends on registered AArch64 target, clang, llvm-dwarfdump, and FileCheck.

## Integration Points
Covers clang-to-LLVM-to-DWARF call-site metadata generation for an indirect virtual call.

## Risks
It is highly target/triple specific and checks DWARF spelling/order details.

## Test/Build Signals
RUN pipes object output to `llvm-dwarfdump --debug-info` and checks `DW_TAG_GNU_call_site` and tail-call attributes.
