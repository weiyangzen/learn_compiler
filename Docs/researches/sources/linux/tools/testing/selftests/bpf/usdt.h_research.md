# Research: sources/linux/tools/testing/selftests/bpf/usdt.h

## Purpose
`usdt.h` is a single-header USDT implementation used by BPF selftests and sample target programs. It provides macros for defining semaphore-less, implicit-semaphore, and explicit-semaphore user statically defined tracepoints that are binary-compatible with SystemTap SDT notes.

## Important APIs/data structures
Public macros include `USDT()`, `USDT_WITH_SEMA()`, `USDT_IS_ACTIVE()`, `USDT_DEFINE_SEMA()`, `USDT_DECLARE_SEMA()`, `USDT_SEMA_IS_ACTIVE()`, and `USDT_WITH_EXPLICIT_SEMA()`. `struct usdt_sema` stores the two-byte active counter. Internal macro families generate assembler strings, note sections, semaphore definitions in `.probes`, argument operand descriptors for up to 12 arguments, architecture-specific NOPs, and signedness/size metadata.

## Control flow
Each public probe macro expands to `__usdt_probe()`, which emits a NOP at the probe site, writes `.note.stapsdt` metadata describing provider/group, probe name, semaphore address, base address, and argument operands, and ensures `.stapsdt.base` exists. Semaphore variants additionally define or reference the corresponding semaphore storage before emitting the note.

## Dependencies
It depends on GNU-style inline assembly, compiler support for variadic macros and statement expressions, architecture-specific assembler syntax, and C/C++ type inspection builtins/templates. It is designed to be included by both C and C++ sources.

## Integration points
`urandom_read*`, `usdt_1.c`, `usdt_2.c`, and other tracing targets include this header to expose USDT probe sites for BPF/libbpf attach tests. The emitted note format is consumed by BPF tracers, bpftrace, SystemTap-compatible tooling, and kernel USDT semaphore activation.

## Risks
The macro layer is complex and highly compiler/architecture-sensitive. The `USDT_WITH_EXPLICIT_SEMA` branch appears to invert the intended `__VA_OPT__` handling relative to the surrounding macros, which is a risk for zero-argument explicit-semaphore probes on newer language modes. Argument constraints can fail with complex operands. ELF note relocation limits mean semaphores are not safely shared across DSOs despite C symbol visibility.

## Test/build signals
Build success across target architectures is the primary signal. Runtime validation comes from tools discovering `.note.stapsdt` entries, attaching to probe NOPs, reading arguments correctly, and seeing semaphore active counters change when traced.
