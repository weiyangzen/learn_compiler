# Research: sources/linux/arch/s390/kvm/intercept.c

## Purpose
`intercept.c` is the top-level in-kernel dispatcher for s390 SIE intercepts. It inspects the intercept code produced by the hardware, routes control to instruction/program/interrupt/PV handlers, injects guest program checks when possible, and decides when execution must fall back to userspace.

## Important APIs/Data Structures
- `kvm_handle_sie_intercept()` is the central dispatcher.
- `kvm_s390_get_ilen()` derives intercepted instruction length from SIE state.
- Major handlers include `handle_stop()`, `handle_validity()`, `handle_instruction()`, `handle_prog()`, `handle_external_interrupt()`, `handle_partial_execution()`, `handle_sthyi()`, `handle_operexc()`, and `handle_pv_notification()`.
- `inject_prog_on_prog_intercept()` translates SIE program-interruption state into `struct kvm_s390_pgm_info`.
- `handle_itdb()` restores transaction-diagnostic state into guest lowcore when needed.

## Control Flow
- `kvm_handle_sie_intercept()` first rejects ucontrol guests for in-kernel handling, then switches on `icptcode`.
- Instruction intercepts route through `handle_instruction()`, which dispatches by primary opcode byte to other s390 KVM emulation units such as DIAG, SIGP, B2/B9/E3/E5/EB handlers, and LPSW/STCTL/LCTL handlers.
- Program intercepts go through `handle_prog()`. That path can hand PER events to `guestdbg.c`, reject unsupported protected-virtualization loops, optionally restore ITDB state, and finally inject a guest program interruption using the SIE-provided metadata.
- External-interrupt intercepts either inject a corresponding virtual interrupt or drop to userspace if guest PSW state would cause an interrupt loop.
- Partial-execution intercepts currently special-case `MVPG` and `SIGP`; `MVPG` explicitly uses `guest_translate_address_with_key()` and `kvm_s390_faultin_gfn_simple()` to pre-fault the accessed source/destination pages before retrying the instruction.
- PV notification intercepts handle protected-virtualization prefix, SCLP, and UVC notifications, then fall back to normal instruction emulation if needed.
- After many intercept classes, `should_handle_per_ifetch()` may trigger a follow-up PER ifetch handler so debugger-driven ifetch events are not lost even when the primary instruction path succeeded or deferred to userspace.

## Dependencies
- Core KVM and s390 architecture headers for interrupt codes, UV/PV helpers, SIE block layouts, and lowcore access.
- `gaccess.h` and `faultin.h` for translation and page fault-in during partial execution and lowcore/program-check handling.
- `diag.c`, `guestdbg.c`, and other instruction-emulation units reached through `kvm-s390.h`.

## Integration Points
- This file is the fan-in point for almost every other `arch/s390/kvm` execution helper.
- Program-check metadata built here or by callees feeds `kvm_s390_inject_prog_irq()` / `kvm_s390_inject_program_int()`.
- Userspace exits such as `KVM_EXIT_S390_RESET`, unsupported instructions, and some PV retry cases are reached through return codes propagated from this dispatcher.
- PER debug logic from `guestdbg.c` is woven directly into both program-interrupt and post-instruction-ifetch handling.

## Risks
- Return-code conventions are overloaded: `0`, positive guest PIC codes, negative host errors, and `-EOPNOTSUPP` userspace fallbacks all coexist.
- Several handlers are explicitly preventing endless loops by inspecting guest PSWs and protected-virtualization state; regressions there could livelock a VCPU.
- The dispatcher is sensitive to exact opcode/intercept decoding, especially for partial execution and PV notification cases where similar opcodes have different handling paths.
- Because this is the central switch, any missing case silently changes whether work happens in-kernel or is punted to userspace.

## Test/Build Signals
- The file increments per-intercept statistics and emits extensive tracepoints, which are strong runtime observability signals.
- Build-time integration is broad: successful compilation requires matching prototypes across many emulation units named in `kvm-s390.h`.
- There are no dedicated tests in the file; practical validation comes from running guests that exercise stop, program-check, external interrupt, DIAG, SIGP, STHYI, and PV intercept paths.
