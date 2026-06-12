# Research: sources/linux/sound/soc/sof/ipc4-telemetry.h

## Purpose
`ipc4-telemetry.h` defines the binary coredump/exception telemetry format used by IPC4 firmware and declares the debugfs node creation entry point. It gives userspace and debugfs readers a structured view of the telemetry slot payload.

## Important APIs/data structures
- `enum sof_ipc4_coredump_tgt_code` identifies target architectures such as x86, ARM Cortex-M, RISC-V, and Xtensa.
- Header magic constants include `COREDUMP_HDR_ID0`, `COREDUMP_HDR_ID1`, and `COREDUMP_ARCH_HDR_ID`.
- Xtensa-specific constants describe block header version, separator magic, AR register count, Intel ADSP SoC code, and toolchain IDs.
- `struct sof_ipc4_coredump_hdr` is the generic coredump header with identifier, version, target code, pointer size, flags, and fatal reason.
- `struct sof_ipc4_coredump_arch_hdr` prefixes architecture-specific payload bytes.
- `struct sof_ipc4_telemetry_slot_data` represents the full slot layout: separator, generic header, architecture header, and flexible architecture data.
- Declares `sof_ipc4_create_exception_debugfs_node()`.

## Control flow
- This header has no executable control flow.
- `ipc4-telemetry.c` exposes the slot payload; parsing of these structures is expected from debug tooling or crash-analysis consumers.

## Dependencies
- Depends on fixed-width integer types and packed layout support from the surrounding kernel include context.
- The function declaration requires `struct snd_sof_dev` to be visible or forward-declared by including code.

## Integration points
- Firmware writes telemetry slots according to these structures.
- The debugfs `exception` file created by `ipc4-telemetry.c` returns data that starts after the separator word, so consumers see the coredump header first.
- Xtensa constants align IPC4 telemetry with SOF/Zephyr or XCC coredump expectations.

## Risks
- Packed binary layout is an ABI; changing fields or constants without firmware/tooling updates breaks crash decoding.
- The flexible `arch_data[]` payload has no intrinsic size in the structure; consumers must bound reads by the debug slot size.
- Target/toolchain constants only describe known formats; unsupported firmware targets may need new values.

## Test/build signals
- Compile checks ensure the debugfs node prototype matches the implementation.
- Binary-layout tests or tooling checks should verify expected header IDs, target code, pointer-size field, and architecture block size against captured firmware telemetry.
- Runtime crash collection should confirm the separator and coredump headers are present in the telemetry debug slot.
