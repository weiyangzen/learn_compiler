# Research: sources/linux/kernel/bpf/bpf_lsm_proto.c

## Purpose

This file provides a strong BPF LSM hook definition for `mmap_file`. Its purpose is to override the generic weak hook declaration with a prototype whose `file` argument name carries the `__nullable` suffix, allowing BTF-based verifier logic to mark that argument as maybe-null.

## Important APIs/Data Structures

- `bpf_lsm_mmap_file(struct file *file__nullable, unsigned long reqprot, unsigned long prot, unsigned long flags)` is the only function in the file.
- The `file__nullable` parameter naming convention is the important data signal. It encodes nullability in BTF-visible parameter metadata.
- The function returns `0`, preserving the default allow/no-error behavior for the BPF LSM hook stub.

## Control Flow

- When this object is linked, its strong `bpf_lsm_mmap_file()` definition replaces the weak generic definition emitted in `bpf_lsm.c`.
- BPF LSM programs attach to the same hook symbol, but verifier metadata can now see that the `struct file *` context argument may be NULL.
- Runtime execution of this stub has no internal branching and returns success when no BPF program changes the hook outcome.

## Dependencies

- The file includes `<linux/fs.h>` for `struct file` and `<linux/bpf_lsm.h>` for BPF LSM declarations.
- It depends on the BPF verifier/BTF convention that suffixes such as `__nullable` on parameter names are consumed as pointer metadata.
- It depends on the weak hook generation in `bpf_lsm.c` being replaceable by a strong symbol with the same function name and compatible signature.

## Integration Points

- This is a narrow integration point between LSM hook prototypes and BPF context validation. It makes `mmap_file` safer for BPF programs by forcing a NULL check before dereferencing the file argument.
- The hook remains part of the broader `bpf_lsm_hooks` and `sleepable_lsm_hooks` classification in `bpf_lsm.c`.
- Any BPF program attached to `bpf_lsm_mmap_file` receives verifier treatment derived from this strong prototype.

## Risks

- The behavior relies on the parameter suffix being preserved in BTF. Renaming the parameter without the suffix would silently weaken verifier nullability enforcement.
- The strong definition must remain signature-compatible with the generated LSM hook declaration. Prototype drift could cause build or attach-target inconsistencies.
- Because the body always returns `0`, all meaningful policy behavior must come from attached BPF programs or surrounding LSM dispatch.

## Test/Build Signals

- Build signal: the kernel must link without duplicate-symbol or prototype mismatch errors against the weak hook generated in `bpf_lsm.c`.
- Verifier signal: a BPF LSM program for `mmap_file` should be required to check the `file` argument for NULL before dereference.
- Runtime signal: with no attached BPF policy changing the result, the hook stub should preserve a zero return value.
- Regression signal: BTF inspection should show the nullable marker on the `file` argument name.
