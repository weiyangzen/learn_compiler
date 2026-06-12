# Research: sources/linux/usr/gen_init_cpio.c

## Purpose
Host utility that converts a textual initramfs file list into a `newc` cpio archive for kernel embedding.

## Important APIs/data structures
Handlers cover `file`, `dir`, `nod`, `slink`, `pipe`, and `sock`; helpers push headers/data/padding, compute optional checksums, expand `${VAR}` paths, and write the trailer.

Observed top-level signals: `#define _GNU_SOURCE`, `#define xstr(s) #s`, `#define str(s) xstr(s)`, `#define MIN(a, b) ((a) < (b) ? (a) : (b))`, `#define CPIO_HDR_LEN 110`, `static int push_buf(const char *name, size_t name_len)`, `static int push_pad(size_t padlen)`, `static int push_rest(const char *name, size_t name_len)`, `static int cpio_trailer(void)`, `static int cpio_mkslink_line(const char *line)`, `static int cpio_mkgeneric_line(const char *line, enum generic_types gt)`, `static int cpio_mkdir_line(const char *line)`.

## Control flow
`main()` parses options for timestamp, checksum, output file, and data alignment, reads the cpio list line by line, dispatches by entry type, writes archive records, and appends `TRAILER!!!`.

## Dependencies
Uses libc file/stat/time/fcntl/unistd APIs and the list format produced by `gen_initramfs.sh` or user-provided files.

## Integration points
Built as a host program by `usr/Makefile` and invoked by `gen_initramfs.sh` during kernel builds.

## Risks
Path length, timestamp range, file size limit, and best-effort alignment all affect archive validity. Parsing is strict and reports line-numbered failures.

## Test/build signals
Compile as hostprog and run against a small list containing file/dir/nod/slink entries; validate with a cpio listing tool.
