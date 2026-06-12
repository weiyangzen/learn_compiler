# Research: sources/linux/tools/testing/selftests/net/lib/Makefile

## Purpose
This Makefile builds and installs shared networking selftest helper artifacts under `net/lib`, including C helpers, BPF objects, Python helpers, shell helpers, YNL support files, and loopback setup support.

## Important APIs/Data Structures
- `CFLAGS` adds warnings, debug/optimization flags, kernel UAPI headers, and the selftests include directory.
- `TEST_FILES` installs YNL code/specs and `ksft_setup_loopback.sh`.
- `TEST_GEN_FILES` builds BPF object files from `*.bpf.c` and native helpers `csum`, `gro`, and `xdp_helper`.
- `TEST_INCLUDES` collects Python and shell library files.

## Control Flow
Kselftest build infrastructure reads the variable lists, includes `../../lib.mk`, then includes `../bpf.mk` to compile `.bpf.c` sources into loadable BPF objects. The Makefile itself contains no explicit custom recipes.

## Dependencies
It depends on the kselftest `lib.mk` framework, the net `bpf.mk` rules, a C compiler, kernel headers through `KHDR_INCLUDES`, and BPF toolchain support for `*.bpf.c` objects.

## Integration Points
The generated helpers are consumed by higher-level networking tests. Python files under `lib/py` are exported as test includes, and YNL specs are made available for Python netlink tests.

## Risks
Header path assumptions are relative to the kernel tree and installed selftest layout. Missing BPF toolchain support or kernel headers will break helper object generation. Since `TEST_GEN_FILES` uses `wildcard *.bpf.c`, new BPF sources are automatically included.

## Test/Build Signals
Successful `make -C tools/testing/selftests/net/lib` should produce `csum`, `gro`, `xdp_helper`, and one `.o` per BPF C source. Kselftest install should preserve `TEST_FILES` and `TEST_INCLUDES`.
