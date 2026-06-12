# Research: sources/linux/tools/testing/selftests/bpf/progs/test_custom_sec_handlers.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_custom_sec_handlers.c` is a BPF selftest source whose purpose is to serve as a focused BPF selftest program for verifier, helper, or libbpf behavior covered by its harness. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `abc1@abc`, `abc2@abc/whatever`, `custom1@custom`, `custom2@custom/something`, `kprobe1@kprobe`, `xyz@xyz/blah`. The program contexts covered are kprobe context.

## Control Flow

Control enters through `abc1` attached at `abc`; `abc2` attached at `abc/whatever`; `custom1` attached at `custom`; `custom2` attached at `custom/something`; `kprobe1` attached at `kprobe`; `xyz` attached at `xyz/blah`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`; local selftest headers `vmlinux.h`; BPF helpers `bpf_copy_from_user`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

The main risk is that this fixture encodes exact verifier, helper, or loader semantics, so otherwise harmless source changes can invalidate the expected selftest outcome. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `abc`, `abc/whatever`, `custom`, `custom/something`, `kprobe`, `xyz/blah`; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
