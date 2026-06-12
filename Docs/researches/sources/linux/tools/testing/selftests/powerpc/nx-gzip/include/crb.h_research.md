# Research: sources/linux/tools/testing/selftests/powerpc/nx-gzip/include/crb.h

## Purpose
Defines constants and structures for NX coprocessor request/completion blocks used by compression accelerator jobs.

## Important APIs/Data Structures
Provides CCW/CCB/CRB bit masks and request block layouts that combine NX command, completion, status, and data-descriptor metadata.

## Control Flow
Compression/decompression code fills CRB fields, points them at CPB and DDE data, submits through VAS, and later decodes completion/status fields based on these definitions.

## Dependencies
Includes `<linux/types.h>` and `nx.h`; relies on aligned structures and endian-aware accessor macros from NX headers.

## Integration Points
Included by `gunz_test.c` and request-building code that needs direct access to CRB command/status definitions.

## Risks
Hardware ABI drift or wrong alignment/endian handling can produce failed accelerator commands or silent data corruption. The definitions are tightly coupled to the NX user manual.

## Test/Build Signals
Successful NX job submission and expected CSB/CRB completion decoding are runtime signals that these layout definitions match the hardware/kernel interface.
