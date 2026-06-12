# Research: sources/linux/tools/testing/selftests/x86/bugs/its_indirect_alignment.py

## Purpose
This Python test verifies that runtime-patched indirect call/jump sites for ITS mitigation land at safe aligned addresses or branch to appropriate ITS thunks.

## Important APIs/Data Structures
It reads `.retpoline_sites` from `vmlinux`, resolves live kernel symbols through drgn, disassembles `vmlinux` and `/proc/kcore` bytes with Capstone, and compares each patched site. Key symbols include `__retpoline_sites` and `__x86_indirect_its_thunk_r15`.

## Control Flow
The script skips unless sysfs reports `Aligned branch/return thunks` and retpolines are not deployed. It verifies dependencies, optionally installs a user-provided `vmlinux`, parses patch-site offsets, maps them to live kernel addresses, disassembles each site, classifies safe/unsafe alignment and thunk targets, then summarizes pass/fail/unknown counts.

## Dependencies
It depends on Python modules `drgn`, `elftools`, and `capstone`, a matching `vmlinux` under `/usr/lib/debug/lib/modules/$(uname -r)/vmlinux` or as an argument, and access to live kernel memory.

## Integration Points
It uses `common.py` for sysfs checks, ELF parsing, patch-site decoding, and Capstone setup. It is listed in the x86 bugs Makefile as a kselftest script.

## Risks
The test is sensitive to exact kernel image/runtime alignment, symbol availability, and instruction decoding assumptions. Unexpected instruction forms are counted as unknown rather than always failing.

## Test/Build Signals
It prints the selected `vmlinux`, section addresses, site-by-site disassembly, and a final summary. Any failed site produces a kselftest failure; zero failed sites pass even if unknowns were recorded.
