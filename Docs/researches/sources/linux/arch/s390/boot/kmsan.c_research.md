# Research: sources/linux/arch/s390/boot/kmsan.c

## Purpose
This file is the boot-side compatibility stub for KMSAN. It satisfies references to kmsan_unpoison_memory in contexts where the early boot environment cannot provide a full KMSAN runtime.

## Important APIs/Data Structures
Its entire API is the exported function kmsan_unpoison_memory(const void *address, size_t size). There are no local data structures or side channels.

## Control Flow
The function body is intentionally empty, so all control flow is simply a no-op return. This tells the rest of the boot code that there is nothing meaningful to do for unpoisoning at this stage.

## Dependencies
It only depends on the linux/kmsan-checks.h declaration surface. There are no runtime dependencies beyond successful linkage.

## Integration Points
The file integrates by letting early boot code compile unchanged even when code paths are annotated for KMSAN-aware kernels. startup.c also includes KMSAN-related layout adjustments elsewhere, so this stub completes the early-boot half of that story.

## Risks
Because it is a stub, it can hide assumptions that would be wrong in a fully instrumented environment. The design intentionally trades sanitizer fidelity for boot simplicity, so misusing it outside the intended early context would silently drop diagnostics.

## Test/Build Signals
The main signal is link success in KMSAN-enabled configurations. There is no functional runtime output; correctness is inferred from the boot image building and from KMSAN support taking over only after the full kernel runtime is active.
