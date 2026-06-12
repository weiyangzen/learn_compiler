# Research: sources/linux/tools/testing/selftests/bpf/verifier/precise.c

## Purpose
This verifier fixture defines targeted BPF instruction-array tests for scalar precision propagation. The cases exercise `mark_precise` behavior through pointer arithmetic, stack stores, helper arguments, subprogram frames, spilled registers, callback paths, and precision pruning.

## Important APIs/data structures
- Uses verifier-test descriptors with fields such as `.insns`, `.prog_type`, `.result`, `.errstr`, `.flags`, `.retval`, and map fixups.
- Uses BPF instruction macros including `BPF_MOV64_*`, `BPF_ALU64_*`, `BPF_JMP_*`, `BPF_LDX_MEM`, `BPF_STX_MEM`, `BPF_EMIT_CALL`, and `BPF_RAW_INSN`.
- References helper semantics for `bpf_map_lookup_elem`, `bpf_probe_read_kernel`, `bpf_ringbuf_reserve`, `bpf_loop`, and callback/subprogram call instructions.
- Uses expected verbose verifier log fragments as data, making the file a regression oracle for precise-state backtracking.

## Control flow
The file is declarative. The selftest harness compiles these entries into verifier tests, applies requested map fixups, loads each synthetic BPF program, and compares verifier accept/reject results plus selected log text. Individual programs create branch points, helper calls, stack spills, and subprogram calls to force verifier precision marking along specific predecessor chains.

## Dependencies
The file depends on the BPF verifier test harness that defines the descriptor syntax and instruction macros. It also depends on UAPI BPF program types, helper IDs, map-fixup support, and verifier log wording remaining stable enough for `.errstr` matching.

## Integration points
It integrates into the broader `tools/testing/selftests/bpf` verifier corpus, most likely through an include-driven test registry. Kernel verifier changes that alter scalar precision tracking, stack slot tracking, callback handling, or verbose log formatting can surface through these entries.

## Risks
- The tests intentionally match detailed verifier logs, so harmless wording or instruction-index changes can cause failures.
- Some cases depend on subtle verifier pruning and parent-state behavior; broad verifier refactors can accidentally preserve accept/reject while changing precision evidence.
- Helper argument constraints and map-value pointer arithmetic are easy to misinterpret when changing these programs.

## Test/build signals
Build signal is successful compilation of the BPF verifier selftest harness including this fixture. Runtime signal is the verifier selftest reporting the expected accept/reject result, return value where present, and verbose `mark_precise` excerpts for each named case.
