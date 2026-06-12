# Research: sources/linux/drivers/crypto/intel/ixp4xx/ixp4xx_crypto.c

## Purpose
This file is the full Intel IXP4xx NPE crypto driver. It owns descriptor management, DMA buffer chaining, queue/interrupt handling, Security Association setup, fallback handling, Crypto API registration, and platform-driver probe/remove for the IXP4xx hardware accelerator.

## Important APIs/Data Structures
- Core descriptor types are `struct buffer_desc` and `struct crypt_ctl`, which model hardware DMA chains and per-request control blocks.
- Per-transform state lives in `struct ixp_ctx`, split into encrypt/decrypt SA directions plus auth/encryption keys, salt/nonce state, and a software fallback skcipher.
- Algorithm metadata is carried by `struct ixp_alg` and `struct ixp_aead_alg`, each embedding a Crypto API algorithm object plus NPE configuration words.
- Global state includes NPE queues (`send_qid`, `recv_qid`), DMA pools (`buffer_pool`, `ctx_pool`), descriptor memory (`crypt_virt`, `crypt_phys`), and the probed `platform_device`.

## Control Flow
- `ixp_crypto_probe()` stores the platform device, calls `init_ixp_crypto()` to allocate descriptors, configure queues/NPE messaging, and detect AES support, then registers skcipher and AEAD algorithms from static tables.
- Request submission flows through `ablk_perform()` for skcipher and `aead_perform()` for authenc AEAD. These functions build DMA chains, fill `crypt_ctl`, program offsets/lengths, and enqueue work to the NPE queue.
- Completion runs from queue-driven interrupt/tasklet handling: `irqhandler()` schedules `crypto_done_action()`, which drains completions and lets `one_packet()` finish requests, update IVs or MAC state, and invoke Crypto API callbacks.
- Key/setup paths are split across `setup_cipher()`, `setup_auth()`, `gen_rev_aes_key()`, and algorithm-specific `setkey` helpers.
- `ixp_crypto_remove()` unregisters algorithms and tears down pools, queues, and NPE resources via `release_ixp_crypto()`.

## Dependencies
- Linux Crypto API for skcipher, AEAD, authenc, AES/DES helpers, HMAC, SHA1, and scatterwalk support.
- IXP4xx SoC services from `linux/soc/ixp4xx/npe.h` and `qmgr.h`.
- DMA pools, scatter-gather mapping, tasklets, interrupts, and platform-device infrastructure.

## Integration Points
- Registers multiple synchronous-looking but actually asynchronous Crypto API implementations, with `-ixp4xx` driver names appended at probe time.
- Uses software fallback for unsupported or awkward cases, especially AES key sizes/modes that hardware cannot handle cleanly.
- Relies on DT matching through `compatible = "intel,ixp4xx-crypto"`.

## Risks
- The driver is highly stateful and globally scoped; only one hardware instance is effectively assumed.
- Complex DMA-chain lifetime rules and split interrupt/tasklet completion paths make cleanup bugs or double-unmap bugs plausible.
- The `support_aes` gate means algorithm registration changes based on runtime detection, so configuration and runtime capability can diverge.
- Security-sensitive material is copied into driver-managed contexts; any missing zeroization outside the visible cleanup paths would matter.

## Test/Build Signals
- Build is enabled by `CONFIG_CRYPTO_DEV_IXP4XX` and depends on queue-manager/NPE support.
- Runtime signals include successful platform probe, NPE queue initialization, and registration of skcipher/authenc algorithms with `-ixp4xx` driver names.
- Functional coverage should include ECB/CBC/CTR skcipher requests, RFC3686 CTR, and authenc AEAD paths, plus fallback scenarios and interrupt-driven completion.
