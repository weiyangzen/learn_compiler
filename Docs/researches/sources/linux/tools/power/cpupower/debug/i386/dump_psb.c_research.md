# Research: sources/linux/tools/power/cpupower/debug/i386/dump_psb.c

## Purpose

`dump_psb.c` scans the BIOS memory area for AMD K7 PowerNow PSB/PST tables and prints decoded P-state frequency/voltage entries.

## Important APIs and Data Structures

It defines packed `struct psb_header` and `struct pst_header`, lookup tables `fid_to_mult[]` and `vid_to_voltage[]`, globals for relevant CPUID, FSB, and settling time, and helpers `decode_pst()`, `decode_psb()`, `print_help()`, and `main()`.

## Control Flow

The program parses `-r` and `-n`, opens `/dev/mem`, mmaps the 0xc0000-0xfffff BIOS region, scans every 16 bytes for `AMDK7PNOW!`, and decodes matching PSB/PST records, optionally filtering CPUID or overriding table count.

## Dependencies

It depends on `/dev/mem` access, root privileges, x86 BIOS memory layout, POSIX mmap, and getopt-long support.

## Integration Points

It is a standalone debug utility built by the i386 Makefile for legacy PowerNow analysis.

## Risks

Reading `/dev/mem` is privileged and often restricted. The code trusts firmware table structure after signature/version checks, so malformed data can lead to misleading output or out-of-region reads.

## Test and Build Signals

Signals include successful compile, graceful failure without `/dev/mem`, help output, and decoded PSB data on supported legacy systems.
