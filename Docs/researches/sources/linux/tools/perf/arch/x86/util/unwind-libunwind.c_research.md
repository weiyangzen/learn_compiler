# Research: sources/linux/tools/perf/arch/x86/util/unwind-libunwind.c

## Purpose
This file maps libunwind register identifiers to perf's x86 register identifiers for callchain unwinding.

## Important APIs/Data Structures
- `LIBUNWIND__ARCH_REG_ID(int regnum)` is defined for x86_64 when `HAVE_ARCH_X86_64_SUPPORT` is set and for 32-bit x86 otherwise.
- The x86_64 mapping covers RAX, RDX, RCX, RBX, RSI, RDI, RBP, RSP, R8-R15, and RIP.
- The 32-bit mapping covers EAX, EDX, ECX, EBX, ESI, EDI, EBP, ESP, and EIP.

## Control Flow
The function switches on a libunwind register number and returns the corresponding `PERF_REG_X86_*` enum value. Unknown registers emit a perf error message and return `-EINVAL`.

## Dependencies
When `REMOTE_UNWIND_LIBUNWIND` is not defined, the file includes libunwind, `perf_regs.h`, and perf unwind utilities. It also depends on perf debug output and errno constants.

## Integration Points
Perf's libunwind-based unwinder calls this architecture function to translate unwind cursor registers into perf sample register IDs. The build selects the 64-bit or 32-bit mapping through architecture support macros.

## Risks
The mapping is intentionally limited to general-purpose registers used by stack unwinding; new register needs require explicit switch additions. Build guards mean include availability and macro definitions must match the configured unwind mode.

## Test/Build Signals
Build signals include successful libunwind-enabled x86 perf compilation for both x86_64 and 32-bit configurations. Runtime signals include valid user callchains and `unwind: invalid reg id` errors only for unsupported libunwind registers.
