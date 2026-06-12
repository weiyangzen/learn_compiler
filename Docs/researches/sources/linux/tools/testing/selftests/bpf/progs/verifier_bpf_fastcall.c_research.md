# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_bpf_fastcall.c

## Purpose
This verifier/JIT-oriented file tests recognition of BPF fastcall stack-spill patterns and interactions with helpers, subprograms, kfuncs, loops, may-goto, and stack depth accounting.

## Important APIs and Data Structures
The file contains many raw tracepoint programs plus a cgroup Unix socket program. It uses helpers/kfuncs such as `bpf_loop_interaction1`, `bpf_loop_interaction2`, `bpf_cast_to_kern_ctx`, `bpf_rdonly_cast`, and `bpf_core_type_id_kernel`. Embedded log messages assert stack depths such as 8, 16, 24, 32, 40, and 512 bytes.

## Control Flow
Programs intentionally form correct or near-correct fastcall patterns, then perturb register, base, offset, instruction, size, or helper interactions. Other programs test that subprogram stack offsets remain independent and that cumulative stack depth is accounted correctly.

## Dependencies
The source depends on raw tracepoint verification, BTF/CO-RE kfunc support, BPF loop helpers, and architecture-sensitive fastcall/JIT rules.

## Integration Points
The verifier runner checks success and log output. The file also integrates with kernel BPF selftest helper functions declared through included headers.

## Risks
Fastcall recognition is architecture- and compiler-sensitive. Stack-depth log expectations can change with verifier accounting improvements.

## Test/Build Signals
Expected signals are successful verification for all annotated programs and matching stack-depth log messages.
