# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/summarization.c

## Purpose
This file tests verifier side-effect summarization for freplace programs. It checks when extension programs that change packet data or may sleep are allowed to replace main programs or subprograms with compatible side-effect properties.

## Important APIs/data structures
The test uses `summarization` and `summarization_freplace` skeletons, `bpf_program__set_autoload`, `bpf_program__set_autoattach`, `bpf_program__set_attach_target`, libbpf verifier log options, and a table of main/replacement function metadata. Error substrings include `"Extension program changes packet data"` and `"Extension program may sleep"`.

## Control flow
`test_summarization_freplace()` iterates packet-data and sleepability test matrices. For each combination it builds a subtest name and calls `test_aux()`. `test_aux()` loads only the selected main program, opens the freplace object, enables the selected replacement program, sets its attach target to the chosen main/subprogram, loads it, and asserts success or verifier failure based on whether the replacement has no stronger side effect than the target.

## Dependencies
Dependencies include generated skeletons, libbpf freplace support, verifier log capture, and the companion BPF program names used in the matrix.

## Integration points
The file integrates freplace attach-target metadata with verifier summarization of global subprogram effects. It also uses test environment verbosity to conditionally print verifier logs.

## Risks
Verifier diagnostics are matched by substring, so wording changes can affect negative tests. Sleepable helper replacement is partially future-facing and can skip when current kernels reject it for sleepable-helper reasons.

## Test/build signals
Passing signals are successful main object load, expected freplace load success for compatible replacements, expected verifier rejection for incompatible replacements, and matching verifier error substrings for failures.
