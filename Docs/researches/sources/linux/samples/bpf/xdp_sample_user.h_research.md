# Research: sources/linux/samples/bpf/xdp_sample_user.h

## Purpose
- Public user-space header for XDP sample helpers, defining stat mask bits, exit codes, utility prototypes, safe string copy, and skeleton initialization macros.

## Important APIs/Data Structures
- `enum stats_mask` enumerates selectable statistic groups such as RX, redirect, cpumap, exception, and devmap counters.
- `EXIT_OK`, `EXIT_FAIL`, `EXIT_FAIL_OPTION`, `EXIT_FAIL_XDP`, `EXIT_FAIL_BPF`, and `EXIT_FAIL_MEM` standardize sample exit codes.
- Function prototypes expose setup, run, attach, usage, driver-name, and MAC-address helpers.
- `safe_strncpy()` guarantees NUL termination for bounded copies.
- `sample_init_pre_load()` and `DEFINE_SAMPLE_INIT()` macros wire skeleton maps/programs to shared sample initialization and tracepoint attachment.

## Control Flow
- The header expands macros in each sample user program to configure skeleton rodata and attach XDP statistic tracepoints.
- No standalone control flow exists outside inline helper expansion.

## Dependencies
- Depends on libbpf skeleton types in the including file and standard `getopt` option structures for usage printing.
- Must stay aligned with implementation in `xdp_sample_user.c` and BPF maps in `xdp_sample.bpf.c`.

## Integration Points
- Included by XDP sample user programs to avoid duplicating setup and stats code.
- The macros assume generated skeleton fields named `rodata`, `maps`, and `progs`.

## Risks
- Macro-based skeleton access can produce opaque compile errors if a sample skeleton lacks expected fields.
- Stat mask bit changes require updating both printing logic and BPF tracepoint collection.

## Test/Build Signals
- Build signal is successful compilation of sample user programs using `DEFINE_SAMPLE_INIT()`.
- Runtime signal is shared stats initialization and tracepoint attachment working through the generated helper.
