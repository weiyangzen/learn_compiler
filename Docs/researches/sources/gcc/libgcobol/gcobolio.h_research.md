# Research: sources/gcc/libgcobol/gcobolio.h

## Purpose
`gcobolio.h` defines the ABI-critical runtime structures shared between generated COBOL code, `libgcobol`, and related tooling such as the debugger. It is the contract for field descriptors, references into fields, and file-control blocks used by the I/O runtime.

## Important APIs/data structures
- `cblc_field_t` is the core runtime field descriptor. Key members include raw data storage, capacities, name/picture/initial strings, parent linkage, OCCURS bounds, attribute bits, field type, digit metadata, and `encoding/alphabet`.
- `cblc_referlet_t` and `cblc_refer_t` describe slices or references into a field with offsets, sizes, and flags.
- `enum cblc_file_prior_op_t` tracks the most recent file operation (`open`, `start`, `read`, `write`, `rewrite`, `delete`, `close`, `remove`).
- `enum cblc_file_flags_t` tracks optional-file state, prior existence, quoted filename handling, and one-time initialization.
- `cblc_file_t` is the file-control block. Important members include:
  - COBOL-visible metadata: `name`, `filename`, `default_record`, keys, status fields, record length
  - host runtime state: `FILE *file_pointer`, `supplemental`, `implementation`, `errnum`, `io_status`
  - file organization/access metadata: `org`, `access`, `mode_char`, `delimiter`, `stride`, `recent_key`, `prior_op`
  - encoding metadata: `encoding`, `alphabet`

## Control flow
- This file does not execute logic, but it defines the state machine data manipulated by `gfileio.cc`:
  - `__gg__file_init` populates `cblc_file_t`,
  - open/start/read/write/rewrite/delete/close paths update `file_pointer`, `io_status`, `prior_read_location`, `prior_op`, and flags,
  - field-conversion helpers and generated code interpret `cblc_field_t` instances according to the exact member layout here.

## Dependencies
- Standard containers (`map`, `unordered_map`, `vector`) and `<cstdio>`.
- External enums and types such as `cbl_encoding_t`, `cbl_file_org_t`, `cbl_file_access_t`, and `file_status_t`, provided by surrounding runtime headers.
- `supplemental_t` is forward-declared here and concretely defined in `gfileio.h`.

## Integration points
- `constants.cc` statically instantiates many `cblc_field_t` objects against this layout.
- `gfileio.h` and `gfileio.cc` extend `cblc_file_t` with supplemental indexes/holes and implement all file operations against it.
- Compiler-generated structures must match this header exactly; the comments explicitly say mismatches cause immediate crashes.
- Debugger integration relies on the same memory layout.

## Risks
- This is a hard ABI boundary. Reordering, resizing, or reinterpretation of members will break generated binaries, runtime code, or debugger support.
- The comments note exact matching with code generator structures in `structs.cc`/`genapi.c`; maintaining that across repositories or subcomponents is fragile.
- `alphabet` is described inconsistently (`codeset::language` for fields, “Actually `cbl_encoding_t`” for files), which suggests semantic drift risk.
- Many members are raw pointers and manually managed strings, so ownership bugs can easily propagate into runtime crashes.

## Test/build signals
- Build signal: all translation units that construct or consume these structs must compile with consistent type definitions.
- Integration signal: generated COBOL binaries should be able to pass file and field descriptors into `libgcobol` without corruption.
- Runtime signal: file status updates, delimiter handling, and record I/O should mutate `cblc_file_t` predictably across operations.
- Negative signal: ABI mismatches usually manifest as memory corruption or immediate crashes rather than clean test failures.
