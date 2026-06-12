# Research: sources/linux/samples/bpf/offwaketime_user.c

## Purpose
Loads the offwaketime BPF program, waits for a duration, and prints folded stack traces with aggregate blocked time.

## Important APIs/Data Structures
Uses `map_fd[2]` for `counts` and `stackmap`, local `struct key_t`, and helpers `print_ksym`, `print_stack`, `print_stacks`, and `int_exit`.

## Control Flow
`main` loads `/proc/kallsyms`, opens `<argv0>.bpf.o`, loads maps/programs, installs signal handlers, attaches each program, sleeps for an optional delay, then prints stacks. `print_stack` resolves target and waker stack ids through `stackmap` and kallsyms.

## Dependencies
Depends on libbpf, `trace_helpers.h`, kallsyms readability, paired BPF object, and BPF stack trace support.

## Integration Points
Pairs with `offwaketime.bpf.c`; output is suitable for flame graph style folded-stack processing.

## Risks
`links[2]` assumes two programs. Missing kallsyms permissions degrade symbol output. Negative stack ids and collisions need user interpretation.

## Test/Build Signals
A successful run prints semicolon-delimited target/waker stacks and counts after the delay or on SIGINT/SIGTERM.
