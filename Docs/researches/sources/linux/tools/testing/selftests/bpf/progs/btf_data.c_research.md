# Research: sources/linux/tools/testing/selftests/bpf/progs/btf_data.c

## Purpose
Implements a focused BPF selftest object with sections `no SEC hooks`. The program is compiled into the selftests/progs corpus and loaded by a matching user-space test or generic test loader.

## Important APIs/Data Structures
Sections: none declared in this file. Maps/data: no BPF map definition in this file. Functions/callbacks: `func`; BPF_PROG-style wrappers: 0. Globals and knobs: none declared in this file. Kernel/user visible structs or local type references: `S`, `S1`, `root_struct`. Helper/kfunc calls observed: none declared in this file.

## Control Flow
Execution enters through the declared BPF sections and flows through `func`. The code mostly uses straight-line test logic with helper calls and global counters to make the selftest result observable.

## Dependencies
Includes: none declared in this file. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on standard libbpf helper headers and kernel UAPI types.

## Integration Points
Integrated through the selftests BPF build, libbpf skeleton generation, and either generic test_loader annotations or a dedicated user-space test that loads the object.

## Risks
main risk is silent behavioral drift if globals, section names, or expected return values stop matching the user-space harness

## Test/Build Signals
BPF object compilation plus the matching selftest subcase is the practical signal.
