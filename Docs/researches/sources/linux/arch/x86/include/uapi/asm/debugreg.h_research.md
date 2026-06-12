# Research: sources/linux/arch/x86/include/uapi/asm/debugreg.h

## Purpose
Defines the userspace-visible x86 debug register numbers and control/status bitfields used by ptrace, hardware breakpoint configuration, and low-level debug tooling.

## Important APIs/Data Structures
Important macros include `DR_FIRSTADDR` through `DR_CONTROL`, `DR_TRAP*`, `DR_BUS_LOCK`, `DR_STEP`, read/write and length encodings like `DR_RW_*` and `DR_LEN_*`, enable masks, and reserved-bit masks for DR6/DR7.

## Control Flow
No code executes here. Tools and kernel ABI entry points compose DR6/DR7 values using these masks, then interpret trap causes and breakpoint configurations accordingly.

## Dependencies
Standalone UAPI register-description header.

## Integration Points
Used by ptrace, perf/hw-breakpoint tooling, debuggers, and any userspace components that need to program or decode x86 debug registers.

## Risks
Incorrect bit definitions would cause misprogrammed hardware breakpoints or misreported trap reasons. Reserved-bit handling is especially important because writing invalid DR7 encodings can fault or behave unpredictably on hardware.

## Test/Build Signals
Build signal is user/kernel ABI compilation. Runtime signal is working ptrace and hardware breakpoints with correct DR6/DR7 semantics.
