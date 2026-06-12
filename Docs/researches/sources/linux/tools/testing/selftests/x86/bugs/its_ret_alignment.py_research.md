# Research: sources/linux/tools/testing/selftests/x86/bugs/its_ret_alignment.py

## Purpose
This Python test validates ITS return-site alignment by inspecting runtime-patched return sites against `vmlinux` metadata and live kernel memory.

## Important APIs/Data Structures
It reads `.return_sites` from `vmlinux`, resolves `__return_sites` and `its_return_thunk` through drgn, and disassembles live and file-backed instructions with Capstone.

## Control Flow
The script skips unless sysfs reports `Aligned branch/return thunks`. It verifies optional Python dependencies, optionally copies an argument `vmlinux` into the debug module path, reads return-site offsets, maps them to live addresses, disassembles each site, and classifies safe aligned sites, jump-thunk sites, skipped non-return instructions, unknown exceptions, and failures.

## Dependencies
It requires `drgn`, `elftools`, `capstone`, a matching `vmlinux`, live kernel access, and the shared `common.py` helper.

## Integration Points
It is installed by the x86 bugs Makefile and shares helper logic with the indirect alignment test.

## Risks
Results are only valid when `vmlinux` exactly matches the running kernel. Non-return instructions are skipped, while unexpected exceptions are tracked as unknown.

## Test/Build Signals
The script prints section metadata, live symbols, per-site disassembly, and a final count of passed, failed, skipped, and unknown sites. Any failed site fails the kselftest.
