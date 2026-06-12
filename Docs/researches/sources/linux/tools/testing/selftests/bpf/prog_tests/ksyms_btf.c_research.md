# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/ksyms_btf.c

## Purpose
Tests typed kernel symbol resolution through BTF, weak ksym handling, null checks, and write-check rejection behavior.

## Important APIs/Data Structures
Uses `test_ksyms_btf.skel.h`, `test_ksyms_btf_null_check.skel.h`, `test_ksyms_weak.skel.h`, `test_ksyms_weak.lskel.h`, `test_ksyms_btf_write_check.skel.h`, `libbpf_find_kernel_btf`, `bpf_program__set_autoload`, and data fields for typed and typeless weak symbols.

## Control Flow
Named subtests cover basic typed ksym resolution, null-check object loading, weak symbol behavior for normal and light skeletons, and two write-check variants selected by autoload. Each path opens/loads/attaches or intentionally fails load, then validates skeleton data.

## Dependencies
Depends on kernel BTF, libbpf BTF parsing, generated skeleton variants, and symbol availability for `bpf_prog_active` style targets.

## Integration Points
Connects BTF-based ksym relocation with normal skeleton, light skeleton, and verifier write-protection paths in the prog_tests suite.

## Risks
BTF availability and symbol presence vary by kernel. Weak symbol semantics must distinguish absent optional symbols from failed relocation. Write-check subtests may be sensitive to verifier diagnostic changes.

## Test/Build Signals
Subtests include `basic`, `null_check`, `weak_ksyms`, `weak_ksyms_lskel`, `write_check1`, and `write_check2`. Passing signals include successful BTF lookup, attach success for valid cases, expected values for existing and nonexistent weak symbols, and expected load errors for write-check programs.
