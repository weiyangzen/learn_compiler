# Research: sources/linux/arch/s390/crypto/paes_s390.c

## Purpose
This file implements protected-key AES on s390 using the pkey subsystem and CPACF protected-key instructions. It supports ECB, CBC, CTR, and XTS variants through crypto-engine backed skcipher registrations and manages conversion from clear or wrapped input material into protected key blobs that CPACF can consume.

## Important APIs/Data Structures
Important data structures include paes_protkey, s390_paes_ctx, s390_pxts_ctx, and the per-request context structs for ECB, CBC, CTR, and XTS modes. The file defines four skcipher_engine_alg registrations: ecb_paes_alg, cbc_paes_alg, ctr_paes_alg, and xts_paes_alg. Key management centers on paes_ctx_setkey, pxts_ctx_setkey, and the protected-key conversion state machine tracked by PK_STATE_* fields and via_engine counters.

## Control Flow
Initialization registers a pseudo misc device, allocates and starts a crypto engine, queries available protected-key CPACF subfunctions, and registers only the supported modes. For each request, the driver first attempts synchronous execution when possible; if a sleepable or contended path is needed, it queues the work onto the crypto engine. setkey paths populate key material, trigger protected-key conversion as needed, and select a usable function code for the requested mode.

## Dependencies
It depends on CPACF, the pkey subsystem, crypto engine support, internal skcipher APIs, AES and XTS helpers, module infrastructure, atomics, locks, and a shared ctrblk page for CTR mode.

## Integration Points
The Makefile builds it under CONFIG_CRYPTO_PAES_S390. It integrates with the generic crypto layer through standard names like ecb(paes) and xts(paes), while the pseudo misc device exists only to give the crypto engine a device anchor for asynchronous execution.

## Risks
The protected-key lifecycle is the core risk: conversion races, expired key material, or partial support for a mode can produce hard-to-debug failures. Because the driver mixes synchronous fast paths with engine-backed deferred execution, request-context initialization and via_engine accounting must stay exact.

## Test/Build Signals
Useful signals are registration debug logs per mode, successful creation of the pseudo device and engine, and correct operation under both direct and engine-backed request paths. Kernel crypto tests for the registered algorithms are the main functional validation path.
