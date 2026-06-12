# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_ctx.c

## Purpose
This is a broad verifier suite for context pointer handling. It tests direct ctx stores, ctx pointer preservation across helper calls, nullable ctx-derived pointer checks, syscall ctx memory access, helper and kfunc access to ctx memory, and macro-generated ctx rules for multiple program types.

## Important APIs/Data Structures
The file uses `ctx_strncmp_target` and `ctx_snprintf_fmt` as helper inputs, many naked assembly programs, and C syscall programs. Key APIs include `bpf_get_prandom_u32`, `bpf_strncmp`, `bpf_probe_read_kernel`, `bpf_snprintf`, and `bpf_kfunc_call_test_mem_len_pass1`.

## Control Flow
Early naked programs manipulate `r1` as the context pointer and verify when modified ctx pointers become unusable or remain valid for helpers. The syscall section creates fixed, variable, unaligned, negative, unbounded, and `U16_MAX`-adjacent offsets before direct loads/stores or helper/kfunc calls. The final macro-generated matrix repeats ctx-read and helper/kfunc rejection patterns for non-syscall program types.

## Dependencies
The source depends on `linux/bpf.h`, libbpf helpers, `bpf_misc.h`, and kfunc declarations available to the BPF selftests. It relies heavily on verifier metadata for program-context layout, helper argument types, and kfunc memory argument validation.

## Integration Points
Programs are attached under `socket`, `?syscall`, and macro-expanded optional section names. The selftest harness consumes success/failure annotations and precise messages such as "dereference of modified ctx ptr", "variable ctx access", and "outside of the allowed memory range".

## Risks
Verifier ctx access rules are program-type-specific, so adding new ctx capabilities can invalidate expected failures. Diagnostic wording, maximum ctx access size, and zero-sized memory semantics are all fragile integration points.

## Test/Build Signals
Passing signals include accepted syscall ctx direct/helper/kfunc access within bounded ranges and rejected modified, variable, negative, or oversized ctx access in contexts where the verifier disallows it. Build also signals availability of the memory-test kfunc prototype.
