# Research: sources/linux/arch/powerpc/platforms/pseries/hvconsole.c

## Purpose
This file provides the low-level pSeries virtual terminal console data path, wrapping hypervisor console hcalls into Linux-friendly character get/put helpers.

## Important APIs/data structures
The two exported APIs are `hvc_get_chars()` and `hvc_put_chars()`. They use `plpar_hcall()` and `plpar_hcall_norets()` around `H_GET_TERM_CHAR` and `H_PUT_TERM_CHAR`, along with fixed-size hypervisor call buffers sized by `PLPAR_HCALL_BUFSIZE`.

## Control flow
Reads issue `H_GET_TERM_CHAR` for a virtual terminal number, copy the returned big-endian payload words into the caller buffer, and return the character count on success or zero otherwise. Writes clamp the count to `MAX_VIO_PUT_CHARS`, convert the first two payload words to big-endian, issue `H_PUT_TERM_CHAR`, and return either the number of bytes written, `-EAGAIN` for `H_BUSY`, or `-EIO` for other failures.

## Dependencies
The file depends on pSeries hypervisor call wrappers, virtual-terminal ABI definitions from `<asm/hvconsole.h>`, and hypervisor return-code conventions.

## Integration points
This is the architecture backend consumed by the generic hvc console stack and by pSeries console drivers that need direct virtual terminal access.

## Risks
The interface assumes the caller provides at least 16 bytes of storage for writes even if `count` is smaller, matching the hypervisor ABI rather than standard byte-stream expectations. Error handling on read collapses all failures to a zero-length return, which can hide the distinction between no data and actual hcall failure.

## Test/build signals
The object is built when `CONFIG_HVC_CONSOLE` is enabled. Runtime validation is direct: successful console I/O over pSeries virtual terminals and proper retry behavior on `H_BUSY` writes.
