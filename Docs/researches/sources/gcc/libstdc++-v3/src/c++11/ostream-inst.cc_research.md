# Research: sources/gcc/libstdc++-v3/src/c++11/ostream-inst.cc

## Purpose
This file emits explicit instantiations for `basic_ostream`, its manipulators, insertion helpers, and scalar insertion members for standard character types.

## Important APIs/Data Structures
It instantiates `basic_ostream<char>`, manipulators such as `endl`, `ends`, `flush`, `_Setfill`, `_Setiosflags`, `_Resetiosflags`, `_Setbase`, `_Setprecision`, `_Setw`, the helper `__ostream_insert`, and `_M_insert` overloads for integral, floating, boolean, and pointer types. The wide-character branch mirrors this set for `wostream`.

## Control Flow
There is no runtime logic here; the only branches are compile-time configuration for wide-character support and long-double ABI compatibility aliases. The alias block emits weak symbol aliases for historical long-double manglings.

## Dependencies
The file includes `<ostream>` and `<iomanip>`, uses `_GLIBCXX_USE_WCHAR_T`, `_GLIBCXX_USE_LONG_LONG`, and conditionally emits aliases under `_GLIBCXX_LONG_DOUBLE_COMPAT`.

## Integration Points
These instantiations back nearly all formatted output operations in libstdc++ streams. The compatibility aliases help older binaries continue to resolve long-double insertion symbols after ABI changes.

## Risks
The hardcoded alias manglings are sensitive to ABI changes and can silently break compatibility if not maintained. Otherwise, risks are mostly around symbol coverage rather than runtime behavior.

## Test/Build Signals
Validation should include output of all scalar categories, manipulator linkage, and long-double compatibility on targets where alias support is enabled. Wide-stream output should also be covered when available.
