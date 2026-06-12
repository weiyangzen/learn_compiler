# Research: sources/linux/tools/testing/selftests/powerpc/tm/tm-signal-pagefault.c

## Purpose
Combines userfaultfd page faults with transactional signal delivery to test lazy page resolution and TM context handling. This file has 285 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `setup_uf_mem`, `signal_handler`, `have_userfaultfd`, `tm_signal_pagefault`, `main`. Data structures: `uffd_msg`, `uffdio_copy`, `pollfd`, `uffdio_api`, `uffdio_register`, `sigaction`. Key macros/constants: `UF_MEM_SIZE`.

## Control Flow
`main()` registers the named case with `test_harness`; installs signal handlers to inspect or perturb ucontext and restart behavior; enters transactional memory paths and checks abort or checkpointed state.

## Dependencies
Explicit includes/imports: `stdio.h`, `stdlib.h`, `string.h`, `linux/userfaultfd.h`, `poll.h`, `unistd.h`, `sys/ioctl.h`, `sys/syscall.h`, `fcntl.h`, `sys/mman.h`, `pthread.h`, `signal.h`. Additional dependencies: HTM instructions, `<asm/tm.h>`, and local TM helpers.

## Integration Points
Integrates with the transactional-memory kselftest suite, shared TM helpers, and assembly snippets that create precise active, suspended, abort, and signal-return states.

## Risks
HTM availability varies by processor, compatibility mode, and synthetic TM behavior; signal-frame layout and restart behavior are ABI-sensitive and can fail only on specific endian or bitness combinations.

## Test/Build Signals
The binary returns the `test_harness` result and prints pass/fail/skip diagnostics for the named case. Feature probes may skip on unsupported hardware or kernel configuration. TM abort causes and `TEXASR`/`tcheck` state are important runtime signals.
