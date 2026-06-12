# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp5/mdp5_smp.h

## Purpose
`mdp5_smp.h` documents and declares the MDP5 Shared Memory Pool interface. It defines the atomic SMP state carried in MDP5 global state and exposes helpers for calculating, assigning, releasing, committing, and dumping shared memory block allocations.

## Important APIs/Data Structures
`struct mdp5_smp_state` contains the global in-use block bitmap, per-client block bitmaps, and `assigned`/`released` pipe bitmasks that drive prepare/complete commit hardware updates. Public APIs include `mdp5_smp_init()`, `mdp5_smp_dump()`, `mdp5_smp_calculate()`, `mdp5_smp_assign()`, `mdp5_smp_release()`, `mdp5_smp_prepare_commit()`, and `mdp5_smp_complete_commit()`.

## Control Flow
The header's comment defines the key two-stage flow: cloned atomic state is modified during checks; newly assigned blocks are programmed in prepare commit; released clients are cleared only in complete commit after old scanout has stopped. This sequence avoids tearing down non-double-buffered SMP allocations that active hardware still uses.

## Dependencies
The header depends on DRM print types and MSM driver types, plus forward declarations for `struct mdp5_kms`, `struct mdp5_smp`, and `struct mdp5_global_state`. It also relies on bitmap types and `MAX_CLIENTS` from the MDP5 configuration/register environment included by users.

## Integration Points
`struct mdp5_smp_state` is embedded in `struct mdp5_global_state`. Plane and pipe code use the calculate/assign/release functions during atomic checks, and KMS commit callbacks use prepare/complete functions. Debug state printing calls the dump function.

## Risks
Callers must respect the documented commit ordering; bypassing it can free active scanout buffers. The per-client bitmap array size and pipe bitmasks must remain compatible with supported MDP5 clients and `enum mdp5_pipe` values.

## Test/Build Signals
Validation should include atomic commits that add and remove SMP-backed planes, rollback/test-only atomic checks, and debug output confirming total/available block accounting. Build signals include successful compilation with the generated client-count definitions.
