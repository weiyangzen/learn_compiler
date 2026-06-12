# Research: sources/linux/scripts/xz_wrap.sh

## Purpose

`xz_wrap.sh` wraps XZ compression for kernel images, selecting architecture-aware branch/call/jump filters and LZMA2 literal-position options. It aims to improve compression while matching the decoder capabilities used by kernel preboot decompression.

## Important APIs and Data Structures

- `is_enabled()` reads `include/config/auto.conf` to test kernel config symbols.
- `XZ_VERSION=$($XZ --robot --version)` extracts the numeric XZ Utils version for feature gating.
- `SRCARCH` selects architecture-specific `ALIGN` and optional `BCJ` filter values.
- `ALIGN` maps to `LZMA2OPTS`: no extra options for 1-byte alignment, `lp=1` for 2-byte, and `lp=2,lc=2` for 4-byte.
- The final command is `exec $XZ --check=crc32 --threads=1 $BCJ --lzma2=$LZMA2OPTS,dict=128MiB`.

## Control Flow

The script determines the XZ version, initializes `BCJ` empty, then uses a `case` on `SRCARCH` to choose alignment and filters. Some filters are conditional on config or XZ version: ARM Thumb2, MicroMIPS, RISC-V compressed ISA, PowerPC endian mode, ARM64 XZ >= 5.4.0, and RISC-V XZ >= 5.6.0. Unknown architectures warn and default to 2-byte alignment. A second `case` converts alignment into LZMA2 options before executing XZ.

## Dependencies

It depends on `/bin/sh`, `$XZ`, `$SRCARCH`, `grep`, `sed`, `printf`, and `include/config/auto.conf` from a configured kernel build tree. It assumes integer-like XZ robot version values can be compared with shell `-ge`.

## Integration Points

The script is used by architecture build rules when producing XZ-compressed kernel images. Its options must stay aligned with `lib/decompress_unxz.c` decoder support and per-architecture instruction encoding assumptions.

## Risks

Wrong alignment or BCJ selection can reduce compression or produce streams unsupported by early boot decompressors. Version gates must track XZ Utils feature availability. The 128 MiB dictionary improves compression but increases compressor memory usage. Missing `SRCARCH` tuning only warns and guesses, which may hide suboptimal compression.

## Test and Build Signals

Signals include successful image compression for each supported `SRCARCH`, boot-tested decompression, expected warnings for older XZ versions, and no `ALIGN wrong or missing` failure. Config-sensitive paths should be tested with `CONFIG_THUMB2_KERNEL`, `CONFIG_CPU_MICROMIPS`, `CONFIG_RISCV_ISA_C`, and `CONFIG_CPU_BIG_ENDIAN`.
