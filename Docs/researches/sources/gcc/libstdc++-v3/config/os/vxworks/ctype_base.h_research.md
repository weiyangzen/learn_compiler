# Research: sources/gcc/libstdc++-v3/config/os/vxworks/ctype_base.h

## Purpose
This header defines `std::ctype_base` for VxWorks, but unlike simpler ports it selects between two incompatible classification-table schemes depending on VxWorks version and whether the build targets an RTP. It is the main compatibility layer between libstdc++ and multiple generations of VxWorks libc interfaces.

## Important APIs / Data Structures
- For VxWorks versions earlier than 7 in kernel mode, `mask` is `unsigned char`, `__to_type` is `const unsigned char*`, and masks map to `_C_*` constants like `_C_UPPER` and `_C_WHITE_SPACE`.
- For VxWorks 7 or RTP-style environments, `mask` is `short`, `__to_type` is `const short*`, and masks map to `_UP`, `_LO`, `_XA`, `_DI`, and related constants.
- `blank` is conditionally exposed under C++11 in both branches.
- The version split is controlled by `_VXWORKS_MAJOR_LT(7)` and `__RTP__`.

## Control Flow
- There is no runtime control flow, but there is substantial compile-time branching.
- Each branch defines a distinct ABI and set of bit encodings for character classification.

## Dependencies
- Includes `<_vxworks-versions.h>` to evaluate version predicates.
- Depends on either the legacy `_C_*` macros or the newer `_UP`-style macros being available from VxWorks headers.
- Depends on the rest of libstdc++ using the same branch selection consistently.

## Integration Points
- Consumed by `vxworks/ctype_inline.h` and `vxworks/ctype_configure_char.cc`.
- Determines the mask interpretation for every `std::ctype<char>` classification on VxWorks.

## Risks
- The dual-ABI design means the wrong branch selection would be catastrophic: table type, mask width, and bit meanings all differ.
- Portability across VxWorks upgrades depends on `_vxworks-versions.h` accurately characterizing the target environment.
- Composite mask expressions differ across branches and must stay aligned with the corresponding libc tables.

## Test / Build Signals
- Build-time signal is successful compilation under both legacy and newer VxWorks configurations.
- Runtime signal requires test coverage in both branch families, because one branch compiling does not validate the other.
- There are no static assertions checking that selected macros and mask widths correspond to the active VxWorks libc.
