# Research: sources/linux/arch/powerpc/platforms/powernv/Makefile

## Purpose
This Makefile declares the PowerNV platform object composition and a few important per-object build properties. It is the concrete link between Kconfig symbols and the PowerNV implementation units that enter the kernel image.

## Important APIs/Data Structures
- `obj-y` entries for always-built PowerNV objects such as `setup.o`, `opal-call.o`, `opal-async.o`, `idle.o`, `opal-flash.o`, `opal-elog.o`, and `opal-hmi.o`.
- Conditional `obj-$(CONFIG_...)` lists for SMP, fadump, EEH, memtrace, OCXL, PRD, secure boot, and others.
- `KASAN_SANITIZE_<file>.o := n` overrides for files that are unsafe to instrument, especially real-mode or very early error paths.

## Control Flow
- Unconditional objects define the core platform runtime and OPAL plumbing.
- Conditional object lines mirror feature granularity:
  - `CONFIG_SMP` pulls in SMP and subcore logic.
  - `CONFIG_FA_DUMP` and `CONFIG_PRESERVE_FA_DUMP` both select `opal-fadump.o`.
  - `CONFIG_OPAL_CORE`, `CONFIG_EEH`, `CONFIG_PPC_MEMTRACE`, `CONFIG_OCXL_BASE`, and others gate optional subsystems.
- KASAN is explicitly disabled for `idle.o`, `pci-ioda.o`, `pci-ioda-tce.o`, and `setup.o` because those paths execute in contexts where instrumentation is unsafe.

## Dependencies
- Consumes symbols from PowerNV Kconfig and from broader kernel configuration.
- Assumes the surrounding directory provides each referenced object file and its transitive headers.

## Integration Points
- Determines which source files participate in the final PowerNV platform binary.
- Encodes a platform policy about sanitizer safety, especially for real-mode idle and machine-check code.
- Connects high-level features like EEH, fadump, memtrace, and OCXL to their implementation files.

## Risks
- Incorrect object gating can make features appear configured but not linked, or linked without matching config support.
- The sanitizer exclusions are necessary but also reduce dynamic bug-detection coverage in critical code.
- Because many platform services are unconditional, changes here can alter the base PowerNV footprint substantially.

## Test/Build Signals
- The file itself is a build signal: object presence in the final image depends on these lines.
- Sanitizer behavior for selected objects is explicitly shaped here, which is relevant when interpreting KASAN coverage.
- A successful PowerNV build with the expected optional objects linked is the main validation.

