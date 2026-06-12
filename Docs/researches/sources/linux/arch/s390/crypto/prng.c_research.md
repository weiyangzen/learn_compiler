# Research: sources/linux/arch/s390/crypto/prng.c

## Purpose
This file implements the s390 pseudo-random generator character-device and sysfs interface. It supports an older TDES-based mode and a SHA-512 DRBG mode backed by CPACF PRNO, performs instantiation and reseeding, exposes the generator as the prandom misc device, and carries extra logic for entropy generation and FIPS conditional tests.

## Important APIs/Data Structures
Important state is prng_mode, prng_chunk_size, prng_reseed_limit, trng_available, prng_errorflag, and the prng_data_s workspace holding either prng_ws_s or prno_ws_s plus buffers and counters. The external interface is the misc device named prandom with read-only file operations, plus sysfs attributes such as chunksize, byte_counter, errorflag, mode, reseed, reseed_limit, and strength. Key internal APIs include generate_entropy, the TDES instantiate or seed or read helpers, the SHA-512 selftest or instantiate or reseed or generate helpers, and prng_init or prng_exit.

## Control Flow
Module initialization probes CPACF support, chooses SHA-512 mode when available unless the user forces TDES, validates tuning parameters, instantiates the selected generator, and registers the matching misc device. Read calls lock the shared state, optionally reseed, generate chunks into a local buffer, copy bytes to userspace, and preserve leftover SHA-512 bytes when the read is shorter than a full chunk. The SHA-512 path also performs a selftest at instantiate time and a FIPS repeated-output check when fips_enabled is set.

## Dependencies
It depends on CPACF KMC and PRNO or TRNG functions, miscdevice and sysfs infrastructure, generic random input helpers, TOD clock access, FIPS mode state, userspace copy helpers, and ordinary module parameter handling.

## Integration Points
The Makefile builds it under CONFIG_S390_PRNG, and module_cpu_feature_match gates activation on the CPU feature set. Userspace interacts through /dev/prandom and the exported sysfs attributes, while other kernel code can observe the device as a standard miscdevice-backed entropy source.

## Risks
The code mixes hardware DRBG state, userspace I/O, FIPS checks, and parameterized reseeding rules, so lifetime and errorflag handling are sensitive. Another risk is operational confusion: the device name is fixed while the internal mode may switch between TDES and SHA-512 depending on hardware and module parameters.

## Test/Build Signals
Useful signals include successful misc device registration, sensible sysfs attribute values, passing the SHA-512 selftest, and nonzero byte counters during reads. Module parameter validation and explicit errorflag reporting also make failures observable without deep tracing.
