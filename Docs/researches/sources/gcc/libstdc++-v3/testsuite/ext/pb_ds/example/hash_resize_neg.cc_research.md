# Research: sources/gcc/libstdc++-v3/testsuite/ext/pb_ds/example/hash_resize_neg.cc

## Purpose
This non-compiling example shows wrong use of hash-based containers. By default, resize policies don't allow external size access.

## Important APIs/Data Structures
- `cc_hash_table< int, char>`
- `resize()`

## Control Flow
The translation unit defines a default `cc_hash_table`, calls `resize(20)` in `main()`, and relies on the compile-only harness to reject the expression because external resize access is not enabled in the default policy.

## Dependencies
- `ext/pb_ds/assoc_container.hpp`

## Integration Points
This file integrates with the libstdc++ PBDS extension testsuite as both executable documentation and a regression guard for the specific policy/container combination it instantiates. The concrete tags, resize policies, or node-update hooks shown here are the main integration surface with PBDS internals.

## Risks
This is a negative compile test, so its signal depends on expected diagnosis rather than runtime state. It does not verify successful resize behavior.

## Test/Build Signals
The leading compile-only directive and inline `{ dg-error ... }` annotation are the primary test signals. The file passes when the forbidden call remains ill-formed. DejaGNU directives present include: { dg-do compile }; { dg-prune-output "include" }.
