# Research: sources/gcc/libgfortran/caf/libcaf.h

## Purpose
`libcaf.h` is the common ABI header for GNU Fortran coarray runtimes. It defines the enums, opaque handle types, descriptors, and function prototypes that front-end-generated code and backend implementations must agree on.

## Important APIs/data structures
- Standard status enums: `caf_stat_codes_t` and `caf_team_level_t`.
- Registration and deregistration enums: `caf_register_t`, `caf_deregister_t`.
- Opaque runtime handles: `caf_token_t`, `caf_team_t`.
- Descriptor alias `gfc_descriptor_t` and linked-list node `caf_static_t`.
- The exported `_gfortran_caf_*` API surface covering initialization, registration, synchronization, collectives, remote access, atomics, events, locks, failed/stopped image queries, RNG init, and team operations.

## Control flow
The header itself is declarative, but it shapes runtime control flow by fixing signatures. Backends must implement initialization/finalization, memory registration, sync primitives, communication, and teams exactly to this contract. Several APIs take optional `STAT=` and `ERRMSG=` buffers, so implementations are expected to follow the Fortran error-reporting model rather than unconditionally abort.

## Dependencies
- `libgfortran.h` for descriptor and scalar runtime definitions.
- Synchronization with GCC front-end headers noted in comments (`trans.h`, `ISO_FORTRAN_ENV` mirrors).

## Integration points
Both `caf/mpi.c` and `caf/shmem.c` are implementations of this header. Front-end generated coarray code calls these symbols directly, so any ABI drift here would break the compiler/runtime boundary.

## Risks
- Comments explicitly warn that several enums must stay in sync with GCC front-end definitions.
- Many parameters are weakly typed (`void *`, opaque tokens, optional team selectors), so semantic misuse is possible even when compilation succeeds.
- Adding APIs here has broad downstream impact across every backend.

## Test/build signals
- Link-time completeness is the first signal: each selected backend must define the declared entry points.
- Compiler/runtime integration tests for coarray registration, collectives, atomics, and teams validate ABI compatibility.
