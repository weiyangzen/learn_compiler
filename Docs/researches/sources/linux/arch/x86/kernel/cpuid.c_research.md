# Research: sources/linux/arch/x86/kernel/cpuid.c

## Purpose
This file implements the `/dev/cpu/<n>/cpuid` character device, allowing userspace to execute CPUID on a specific online CPU by seeking to an `(EAX, ECX)` tuple and reading 16-byte register blocks.

## Important APIs/data structures
- `struct cpuid_regs_done`: wraps `struct cpuid_regs` with a completion for remote execution synchronization.
- `cpuid_smp_cpuid()`: IPI target callback that runs `cpuid_count()` on the requested CPU.
- `cpuid_read()`: main file read path that dispatches each 16-byte request to the target CPU.
- `cpuid_open()`: validates CPU existence, online state, and CPUID support.
- CPU hotplug create/destroy helpers and `cpuid_class` for device nodes.

## Control flow
- Module init registers the major device range, registers the class, and uses a CPU hotplug state to create one device per online CPU.
- Reads require a byte count divisible by 16; each 16-byte chunk uses the low 32 file-position bits as `EAX` and the high 32 bits as `ECX`.
- `smp_call_function_single_async()` runs `cpuid_smp_cpuid()` on the chosen CPU, the reader waits for completion, copies the resulting register block to userspace, then increments the file position.
- Module exit removes the hotplug state, unregisters the class, and releases the char-device range.

## Dependencies
- SMP IPI and completion infrastructure.
- CPU hotplug, character-device, class/device, and userspace-copy helpers.
- x86 CPUID accessors from `asm/processor.h`.

## Integration points
- Exposes a stable userspace inspection interface commonly used by tooling and diagnostics.
- CPU hotplug ensures device nodes track CPU online/offline state.

## Risks
- The read path is synchronous and one IPI per CPUID tuple, so large reads are expensive.
- Correctness depends on the target CPU staying online between open and read; failures are surfaced as IPI errors.
- The device exposes raw architectural state and should not be assumed to exist in restricted environments.

## Test/build signals
- Runtime validation is straightforward: device nodes appear under `/dev/cpu/*/cpuid`, reads return 16-byte blocks, and offline CPUs reject open with `-ENXIO`.
- Build inclusion requires module support and x86 SMP/device infrastructure.
