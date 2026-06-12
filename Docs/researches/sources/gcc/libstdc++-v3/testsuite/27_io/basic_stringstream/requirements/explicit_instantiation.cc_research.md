# Research: sources/gcc/libstdc++-v3/testsuite/27_io/basic_stringstream/requirements/explicit_instantiation.cc

## Purpose
This file exercises `std::basic_stringstream` as part of basic type and inheritance requirements for the generic or mixed specialization used by the file. The source comments frame it around `27.7.4 - Template class basic_stringstream`; `NB: This file is for testing basic_stringstream with NO OTHER INCLUDES.`. It targets the specialization implied by the source itself.

## Important APIs/Data Structures
- Primary type under test: `std::basic_stringstream`.
- Local helper types: `basic_stringstream`.
- Direct headers: `<sstream>`, `<testsuite_hooks.h>`, `<testsuite_character.h>`.

## Control Flow
The control flow is intentionally minimal and depends on successful compilation or a straight-line `main`. No runtime driver is required beyond compilation; the test passes by forming the required types/expressions.

## Dependencies
Header dependencies are `<sstream>`, `<testsuite_hooks.h>`, `<testsuite_character.h>`. DejaGNU directives require `{ dg-do compile }`. `<testsuite_hooks.h>` supplies the `VERIFY` macro used as the observable oracle.

## Integration Points
The file integrates the stream facade with its underlying string buffer, checking that high-level stream constructors, assignment, `rdbuf()`, `str()`, or `view()` stay aligned with the buffer state.

## Risks
Failures would show up as stream state drift between the facade and the owned string buffer, especially after moves, constructor overload selection, or `str()` replacement.

## Test/Build Signals
The source declares its harness requirements with `{ dg-do compile }`.
