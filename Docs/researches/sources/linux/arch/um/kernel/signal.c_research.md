# Research: sources/linux/arch/um/kernel/signal.c

## Purpose
- Delivers pending Linux signals inside UML, including syscall restart handling and signal-frame setup.

## Important APIs/Data Structures
- Exported symbols/hooks: `EXPORT_SYMBOL(block_signals);`, `EXPORT_SYMBOL(unblock_signals);`.

## Control Flow
- `do_signal()` drains `get_signal()` in a loop and calls `handle_signal()` once per pending delivery.
- `handle_signal()` rewrites restartable syscall return values, chooses the correct signal-stack target, builds either old-style or `siginfo` frames, and finishes with `signal_setup_done()`.

## Dependencies
- Direct includes reference: `<linux/module.h>`, `<linux/ptrace.h>`, `<linux/sched.h>`, `<linux/ftrace.h>`, `<asm/siginfo.h>`, `<asm/signal.h>`, `<asm/unistd.h>`, `<frame_kern.h>`, ....
- This file sits on the kernel-facing side of UML and depends on Linux core subsystems plus the host adapter APIs exposed through `os.h`/SKAS helpers.

## Integration Points
- The file is a glue layer in UML, so its value is mostly at subsystem boundaries rather than as a standalone algorithm.

## Risks
- Async signal context limits what is safe to do here, so reentrancy or masking mistakes can produce rare hangs or lost wakeups.

## Test/Build Signals
- The file is 129 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
