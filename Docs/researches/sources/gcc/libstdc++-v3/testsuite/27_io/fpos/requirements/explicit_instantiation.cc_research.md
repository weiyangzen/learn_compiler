# Research: sources/gcc/libstdc++-v3/testsuite/27_io/fpos/requirements/explicit_instantiation.cc

## Purpose
This file verifies explicit-instantiation requirements for `std::fpos`-related templates. It is a compile-time coverage point for low-level iostream positioning machinery.

## Important APIs/Data Structures
Key surfaced names in this file include `type_t`, `fpos`.
The include set shows the test boundary: `<ios>`, `<testsuite_hooks.h>`, `<testsuite_character.h>`.

## Control Flow
This is a compile-only test with no runtime path. The build succeeds when the header declarations, type aliases, overload set, or conversion expression remain well-formed in this standard mode.

## Dependencies
Direct includes: `<ios>`, `<testsuite_hooks.h>`, `<testsuite_character.h>` `testsuite_hooks.h` supplies the `VERIFY` assertion macro used by libstdc++ runtime tests.

## Integration Points
DejaGNU directives set the execution mode: `dg-do compile `.

## Risks
`fpos` coverage is ABI-sensitive because state layout, integral conversions, iterator difference types, and `mbstate_t` representation can differ by target and library configuration.

## Test/Build Signals
Test mode: compile; language mode: default testsuite mode. Notable anchors: 27.4.3 fpos.
