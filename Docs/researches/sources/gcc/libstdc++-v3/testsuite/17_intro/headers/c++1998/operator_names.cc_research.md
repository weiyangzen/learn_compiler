# Research: sources/gcc/libstdc++-v3/testsuite/17_intro/headers/c++1998/operator_names.cc

## Purpose
This compile-only test checks that libstdc++ headers can still be included when alternative operator keywords are disabled with `-fno-operator-names`.

## Important APIs/Data Structures
The file includes multiple aggregate headers and then declares identifiers named `or`, `xor`, and `and` to confirm they are treated as ordinary identifiers under the selected compiler mode.

## Control Flow
Compilation first loads the headers under `-fno-operator-names`, then parses the identifier declarations. A pass shows the headers did not assume keyword-style operator names were enabled.

## Dependencies
Dependencies are the listed aggregate headers and the compiler flag carried by the dg options.

## Integration Points
It integrates with unusual-but-supported compiler modes and protects header portability for projects that disable alternative operator keywords.

## Risks
It is compile-only and mode-specific; it will not catch unrelated operator-token issues outside the include and declaration path exercised here.

## Test/Build Signals
Compile signal: // { dg-do compile }; // { dg-options "-fno-operator-names" }.
