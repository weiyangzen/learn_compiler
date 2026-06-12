# Research: sources/linux/arch/s390/kernel/stackprotector.c

## Purpose
- Rewrites compiler-emitted stack-canary address loads so s390 code uses the lowcore stack canary location instead of the generic `__stack_chk_guard` symbol, including an early decompressor path.

## Important APIs and Data Structures
- `struct insn_ril`: packed representation of the RIL-format instruction being patched.
- `__stack_protector_apply(start, end, kernel_start)`: validates and rewrites each recorded stack-protector load instruction.
- `stack_protector_verify()`: accepts only `larl`/`lgrl` encodings at the expected patch sites.
- `__stack_chk_guard`: exported symbol retained for compiler/runtime expectations even though patched code loads from lowcore.

## Control Flow
- Patch locations are provided as a table between `__stack_prot_start` and `__stack_prot_end`.
- For each entry, the code converts the virtual address to a writable instruction pointer, verifies the current opcode, computes the lowcore canary address, and rewrites the instruction to `LLILF`.
- Optional debug output prints before/after instruction bytes; decompressor builds panic immediately on unexpected instructions because recovery is not safe.

## Dependencies
- Linker-script emitted `__stack_protector_loc` table, lowcore offsets like `__LC_STACK_CANARY`, and `s390_kernel_write()` for runtime text patching.
- Special decompressor address translations via `__kernel_pa()`/`__kernel_va()`.

## Integration Points
- Consumed by early boot and kernel text-patching flows that finalize stack-protector semantics after relocation.
- Depends on `vmlinux.lds.S` collecting the patch table and on lowcore layout from s390 entry code.

## Risks
- Any mismatch between compiler-generated instructions and verifier expectations causes patch failure or boot panic.
- Wrong canary address computation would silently break stack-smash detection across CPUs/tasks.
- Runtime text modification must respect writable mappings and instruction format exactly.

## Test/Build Signals
- Build-time signals are successful emission of `__stack_protector_loc` records when `CONFIG_STACKPROTECTOR` is enabled.
- Boot/runtime signals are the absence of `stackprot:` emergency diagnostics and correct stack-canary checks during kernel execution.
