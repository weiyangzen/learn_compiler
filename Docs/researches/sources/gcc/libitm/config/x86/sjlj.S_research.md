# Research: sources/gcc/libitm/config/x86/sjlj.S

## Purpose
Implements x86 and x86_64 transactional entry and longjmp assembly, including a custom RTM fast path on x86_64 when assembler support is present. This is one of libitm’s most performance-sensitive architecture stubs because it can start hardware transactions before entering the generic C++ logic.

## Important APIs/Data Structures
Exports `_ITM_beginTransaction` and `GTM_longjmp`, includes `asmcfi.h`, `config.h`, and `cet.h`, and duplicates ABI constants such as `pr_uninstrumentedCode`, `pr_hasNoAbort`, `a_runInstrumentedCode`, and `a_tryHTMFastPath`. The saved layout must match `config/x86/target.h`’s `gtm_jmpbuf`, including the shadow-stack pointer slot when CET shadow stacks are enabled.

## Control Flow
On x86_64 with `HAVE_AS_RTM`, `_ITM_beginTransaction` first checks the serial lock and transaction properties, tries `xbegin`, validates that no serial transaction is active and that HTM fast paths remain enabled, and can return directly with an instrumented or uninstrumented action code. If hardware entry is unavailable or aborts, it falls back to saving the software jump buffer and calling `GTM_begin_transaction`; after that call, a returned `a_tryHTMFastPath` can trigger another RTM retry loop. `GTM_longjmp` restores the saved preserved registers, stack pointer, optional CET shadow-stack position, and jumps to the saved instruction pointer.

## Dependencies
Depends on CET support macros, x86 RTM instructions, the shared serial lock symbol, and the `gtm_jmpbuf` layout in `config/x86/target.h`. The C++ transaction engine in `beginend.cc` cooperates closely with the custom fast-path protocol encoded here.

## Integration Points
This file is the public transactional begin stub on x86 and a direct integration point between assembly RTM handling and the generic HTM retry policy in `beginend.cc`. It also integrates with CET `ENDBR` and shadow-stack behavior for modern control-flow hardening.

## Risks
The custom RTM path duplicates ABI constants and therefore must stay synchronized with C++ definitions. CET support, shadow-stack restoration, and RTM retry coordination all add subtle architecture-specific failure modes that may only surface on modern x86_64 systems with the right toolchain and CPU features.

## Test/Build Signals
Key signals are x86/x86_64 builds with and without RTM/CET support and runtime tests covering software fallback, RTM retries, aborts, and shadow-stack-enabled execution. Missing or incorrect fast-path behavior often appears as wrong action codes or abort loops.
