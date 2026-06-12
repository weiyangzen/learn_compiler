# Research: sources/linux/tools/testing/selftests/bpf/progs/kprobe_multi_verifier.c
## Purpose
This file is a focused Linux BPF selftest source for verifier constraints specific to kprobe.multi programs. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `<bpf/usdt.bpf.h>`, `"bpf_misc.h"`.
- Globals/data symbols: `_license`, `kprobe_session_return_0`, `kprobe_session_return_1`, `kprobe_session_return_2`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `kprobe.session`.
- Probe programs update counters or validate context while attachment type determines entry, return, or session semantics.
- Notable functions/programs:
- `kprobe_session_return_0 [SEC("kprobe.session")]`
- `kprobe_session_return_1 [SEC("kprobe.session")]`
- `kprobe_session_return_2 [SEC("kprobe.session")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros, selftest verifier annotation macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Expected verifier failures are part of the contract; changing code shape, section names, or messages can invalidate the harness even if C still compiles.
- Attachment targets are kernel-symbol dependent and may require matching BTF/kallsyms availability.

## Test/Build Signals
- Source length: 31 lines.
- SEC sections: `license`, `kprobe.session`.
- Annotation profile: mixed verifier fixture with 2 success annotation(s), 1 expected failure annotation(s), and 0 explicit retval check(s).
- Verifier/test attributes present: `__success`, `__failure`.
- Verifier log fragments encoded in source:
- `At program exit the register R0 has smin=2 smax=2 should have been in [0, 1]`
- GPL license section present: yes.
