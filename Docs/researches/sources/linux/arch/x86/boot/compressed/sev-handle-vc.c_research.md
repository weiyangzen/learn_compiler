# Research: sources/linux/arch/x86/boot/compressed/sev-handle-vc.c

## Purpose
Provides the stage-2 compressed-boot #VC handler for SEV-ES/SNP guests. It bundles just enough instruction-decoding and GHCB-backed emulation support to survive intercepted CPUID, I/O, and TSC instructions before the full kernel exception machinery exists.

## Important APIs/Data Structures
- `insn_has_rep_prefix` and `vc_decode_insn` are local instruction-decoder helpers built around `inat.c` and `insn.c`.
- Stub callbacks `insn_get_seg_base`, `vc_write_mem`, `vc_read_mem`, `vc_ioio_check`, and `fault_in_kernel_space` satisfy the shared VC engine in this restricted environment.
- `sev_insn_decode_init` aliases `inat_init_tables` so `sev.c` can initialize decode tables early.
- `do_boot_stage2_vc` is the exported dispatcher that invokes the shared VC handlers for RDTSC/RDTSCP, IOIO, and CPUID exits.

## Control Flow
When an intercepted instruction triggers #VC, `do_boot_stage2_vc` ensures a GHCB exists, invalidates it, initializes an emulation context, checks the opcode bytes, and switches on the exit code. Supported exits dispatch into shared handlers from `vc-shared.c`; success advances the instruction pointer with `vc_finish_insn`, a retry leaves control to the caller, and any other failure terminates the guest immediately.

## Dependencies
Depends on `sev.h`, `misc.h`, instruction-decoder tables, and the included `../../coco/sev/vc-shared.c` implementation, which is outside this file set. It also relies on `sev.c` for GHCB setup and termination services.

## Integration Points
Called from compressed-kernel exception entry points declared in `misc.h`, and paired with `early_setup_ghcb`/`boot_ghcb` from `sev.c`. It is the only path that lets SEV-ES/SNP guests continue executing intercepted instructions during decompression.

## Risks
Support is intentionally narrow: unsupported exit codes terminate the guest. Because key emulation logic lives in an included file outside this subset, only the compressed-stage adapters and dispatch decisions are directly visible here.

## Test/Build Signals
Build signal is successful inclusion of the decoder sources and VC shared logic without forbidden runtime dependencies. Runtime signal is that SEV-ES/SNP guests can survive early CPUID, I/O, and TSC interception during kernel extraction.
