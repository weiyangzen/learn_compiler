# Research: sources/llvm-project/compiler-rt/lib/builtins/aarch64/emupac.cpp

## Purpose
Implements emulated AArch64 pointer authentication for data address signing/authentication using SipHash when the CPU lacks PAC support, while forwarding to real PAC instructions when available.

## Important APIs/Data Structures
Exports C ABI symbols `__emupac_pacda`, `__emupac_autda` via assembly wrappers and implementation functions `__emupac_pacda_impl`/`__emupac_autda_impl`. Important data constants include `max_va_size = 48`, `pac_mask`, `ttbr1_mask`, and the fixed 16-byte `emu_da_key`.

## Control Flow
`pac_supported()` probes `xpaclri`. Signing uses real `pacda` if supported; otherwise it canonicalizes high address bits, hashes the pointer with SipHash-1-3, and inserts hash bits into the PAC field. Authentication uses real `autda` if supported; otherwise it recomputes the hash on the stripped/canonical pointer and traps on mismatch. Assembly wrappers force a frame record and CFI around calls.

## Dependencies
Depends on `<stdint.h>`, `siphash/SipHash.h`, AArch64 inline assembly for `xpaclri`, `pacda`, and `autda`, and platform symbol spelling for Apple vs ELF.

## Integration Points
Integrated where compiler instrumentation lowers PAC operations to emulation calls for portability/testing. The frame-pointer wrapper supports unwinding through auth failures.

## Risks
The file explicitly warns this is not production security: the key is public, VA size is assumed at most 48 bits, and every operation pays function-call/hash overhead. False positives/negatives can arise on address-space configurations outside the assumption.

## Test/Build Signals
Build signals include C++ compilation, AArch64 assembler support for PAuth mnemonics or arch extensions, and linkage of SipHash. Tests should run on PAC and non-PAC machines, checking successful auth, trap on tamper, TTBR1 canonicalization, and unwindability.
