# Research: sources/linux/arch/powerpc/platforms/85xx/mpc85xx.h

## Purpose
This header is the local contract file for `sources/linux/arch/powerpc/platforms/85xx/mpc85xx.h`. It centralizes shared declarations, config-dependent inline stubs, or board-control macros so the corresponding platform C files can call into common helpers without duplicating definitions; the surfaced interface is centered on `mpc85xx_common_publish_devices`, `mpc85xx_cpm2_pic_init`, `mpc85xx_qe_par_io_init`.

## Important APIs/Data Structures
Primary callable declarations are `mpc85xx_common_publish_devices`, `mpc85xx_cpm2_pic_init`, `mpc85xx_qe_par_io_init`. Config-disabled fallback paths are represented with inline stub implementations, so callers can remain unconditional while the linker drops unsupported features.

## Control Flow
There is no runtime control flow in the header itself. The main flow impact comes from which macros expand, which extern declarations are consumed by C files, and whether config-gated inline stubs short-circuit optional functionality at compile time.

## Dependencies
Visible config gates include `CONFIG_CPM2`, `CONFIG_PPC_I8259`, `CONFIG_QUICC_ENGINE`.

## Integration Points
The header integrates by being included from nearby platform C files and by exposing a minimal family-local API or bitfield vocabulary.

## Risks
Most risk is indirect: if declarations, config stubs, or bit definitions drift away from their implementations, callers may compile successfully but exercise the wrong hardware path or silently drop optional functionality.

## Test/Build Signals
Relevant compile-time gates include `CONFIG_CPM2`, `CONFIG_PPC_I8259`, `CONFIG_QUICC_ENGINE`. There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
