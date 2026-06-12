# Research: sources/linux/arch/x86/kernel/cpu/mce/inject.c

## Purpose
This file implements the MCE injection facility used for testing and fault simulation. It exposes debugfs knobs for constructing synthetic machine-check records, can inject via software or selected hardware-assisted paths, and subscribes to the `/dev/mcelog` injector chain.

## Important APIs/data structures
- Global injection state: `static struct mce i_mce`, `inj_type`, `hw_injection_possible`, `mce_inject_cpumask`.
- Debugfs setters/getters for `status`, `misc`, `addr`, `synd`, `ipid`, `bank`, `extcpu`, and flags.
- Injection actions:
  - `raise_poll()`
  - `raise_exception()`
  - `raise_local()`
  - `do_inject()`
- Notifier hook `mce_inject_raise()` registered on the injector chain.
- Module lifecycle: `inject_init()` / `inject_exit()`.

## Control flow
The module initializes a debugfs directory and a set of files representing MCE fields and injection flags, then registers `inject_nb` with the injector chain exported by `dev-mcelog.c`. Userspace prepares `i_mce` through debugfs or writes a full `struct mce` through `/dev/mcelog`; when the notifier fires, `mce_inject_raise()` copies the record and triggers an injection.

The injection backend depends on flags and type. Software injection can emulate a poll path or raise a machine-check exception locally or on target CPUs using IPIs and per-CPU `injectm` state in `core.c`. Hardware-assisted branches prepare MCA MSRs on the target CPU and may toggle Northbridge master settings for AMD-specific scenarios before triggering threshold or deferred interrupts.

The module also publishes a `README` debugfs file describing the interface and checks at init time whether hardware injection is possible on the current platform.

## Dependencies
- `debugfs`, module infrastructure, CPU masks, IPIs, notifier chain support.
- Shared MCE helpers/state from `internal.h`, especially `injectm`, polling, and vendor-specific interrupt vectors.
- Optional legacy `/dev/mcelog` support to receive injected records through the notifier chain.

## Integration points
- Registers with `mce_register_injector_chain()` from `dev-mcelog.c`.
- Uses `core.c` injection-aware MSR wrappers and exception paths.
- Allows exercising `threshold.c`, AMD deferred-error handling, and generic machine-check recovery logic.

## Risks
- This is privileged test infrastructure that touches real MCE paths and sometimes real MSRs; misuse can panic the system or leave hardware state altered.
- The code supports multiple injection styles and vendor-specific paths, which increases the risk of partial emulation mismatches versus real hardware errors.
- Because it is a module with debugfs control, synchronization between per-CPU state, target CPU selection, and IRQ/IPI delivery matters.

## Test/build signals
- Build signals: included only with `CONFIG_X86_MCE_INJECT`.
- Runtime signals: presence of MCE injection debugfs files, successful notifier-triggered injections from `/dev/mcelog`, and observable execution of poll/exception/threshold/deferred paths during tests.
