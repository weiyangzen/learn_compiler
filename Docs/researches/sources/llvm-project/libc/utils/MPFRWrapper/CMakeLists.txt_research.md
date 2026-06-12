# Research: sources/llvm-project/libc/utils/MPFRWrapper/CMakeLists.txt

## Purpose
- Defines or documents CMake integration for MPFR wrapper support utilities and availability checks.

## Important APIs/Data Structures
- Commands detected: _get_common_test_compile_options, add_dependencies, add_library, elseif, endif, if, list, message, target_compile_options, target_include_directories, target_link_directories, target_link_libraries.
- No target entries detected.

## Control Flow
- The file configures wrapper/check targets and dependencies according to the active CMake commands present in this file.

## Dependencies
- Declared libc dependencies include: `libc.hdr.stdint_proxy`, `libc.src.__support.CPP.string`, `libc.src.__support.CPP.string_view`, `libc.src.__support.CPP.type_traits`, `libc.src.__support.FPUtil.bfloat16`, `libc.src.__support.FPUtil.cast`, `libc.src.__support.FPUtil.fp_bits`, `libc.hdr.stdint_proxy`, `libc.src.__support.CPP.array`, `libc.src.__support.CPP.stringstream`, `libc.src.__support.FPUtil.bfloat16`, `libc.src.__support.FPUtil.fp_bits`, `libc.src.__support.FPUtil.fpbits_str`

## Integration Points
- This file integrates sources into CMake targets; only commands present in the listed file were considered.

## Risks
- External MPFR detection and target linkage are the main build risks for all MPFR-backed tests.

## Test/Build Signals
- CMake commands detected: 30; target-like entries detected: 0; file length: 59 lines.
