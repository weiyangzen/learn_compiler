# Research: sources/linux/arch/powerpc/kexec/file_load.c

## Purpose
This file provides PowerPC-common helpers for the `kexec_file_load` path: building the crash-kernel command line and initializing purgatory symbols shared by file-loaded kernels.

## Important APIs/Data Structures
- `setup_kdump_cmdline()` prepends `elfcorehdr=<addr>` to the crash-kernel command line.
- `setup_purgatory()` copies the new kernel’s slave code into purgatory and programs the `kernel` and `dt_offset` symbols.
- `SLAVE_CODE_SIZE` fixes the number of bytes copied from the incoming kernel stub.

## Control Flow
For kdump loads, `setup_kdump_cmdline()` allocates a new command-line buffer, writes the elfcorehdr prefix, checks length, and appends the original cmdline. `setup_purgatory()` snapshots the existing `purgatory_start` contents to preserve the master entry word, copies in the slave code from the new kernel, writes it back, and then populates additional purgatory symbols needed for handoff.

## Dependencies
- Generic kexec image/purgatory symbol APIs and kernel command-line size limits.
- Used by the 64-bit file-loader path.

## Integration Points
- Called from `elf_64.c` and extended by `setup_purgatory_ppc64()` in `file_load_64.c`.
- Directly influences the crash kernel’s boot arguments and early purgatory handoff state.

## Risks
- Purgatory symbol programming is binary-interface sensitive; wrong sizes or symbol names break handoff at reboot time.
- Command-line growth must stay within `COMMAND_LINE_SIZE`, especially for crash kernels.

## Test/Build Signals
- Built with `CONFIG_KEXEC_FILE`.
- Validation comes from successful file-based kexec boots and correct `elfcorehdr=` propagation for kdump kernels.
