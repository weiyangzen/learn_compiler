# Research: sources/linux/tools/testing/selftests/x86/xstate.h

## Purpose
Defines shared x86 extended-state structures and inline helpers used by xstate selftests.

## Important APIs/Data Structures
Provides `struct xfeature`, `struct xsave_buffer`, `struct xstate_info`, XSAVE layout constants, and inline routines `xsave()`, `xrstor()`, `get_xbuf_size()`, `get_xstate_info()`, `clear_xstate_header()`, `set_xstatebv()`, `get_fpx_sw_bytes_features()`, and `set_rand_data()`.

## Control Flow
Callers query CPUID leaves to size buffers and enumerate features, prepare XSAVE headers, fill feature payloads, and execute XSAVE/XRSTOR to move processor state to/from memory.

## Dependencies
Depends on x86 CPUID/XSAVE instruction availability, `stdint.h`, and kselftest reporting helpers.

## Integration Points
Shared by `xstate.c` and any x86 selftest needing structured XSAVE buffer construction.

## Risks
Incorrect offsets or feature masks can corrupt XSAVE areas or trigger processor faults; CPUID interpretation must match architectural layout.

## Test/Build Signals
Header correctness is validated indirectly by xstate tests building and passing state comparison checks.
