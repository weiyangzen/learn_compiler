# Research: sources/linux/include/crypto/algapi.h

## Purpose
Declares the lower-level crypto algorithm API for registering algorithms, templates, instances, spawns, request queues, scatter-walk state, DMA alignment, notifiers, and completion helpers.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_ALGAPI_H`, `MAX_ALGAPI_BLOCKSIZE`, `MAX_ALGAPI_ALIGNMASK`, `MAX_CIPHER_BLOCKSIZE`, `MAX_CIPHER_ALIGNMASK`, `CRYPTO_DMA_ALIGN`, `CRYPTO_DMA_PADDING`, `MODULE_ALIAS_CRYPTO`, `crypto_inst_setname`, `crypto_inst_setname_1`, `crypto_inst_setname_2`, `CRYPTO_ALG_INHERITED_FLAGS`. Important data structures/types include `crypto_aead`, `crypto_instance`, `module`, `notifier_block`, `rtattr`, `scatterlist`, `seq_file`, `sk_buff`, `crypto_no_such_thing`, `crypto_template`, `crypto_spawn`, `crypto_queue`. Important callable APIs include `crypto_register_alg`, `crypto_unregister_alg`, `crypto_register_algs`, `crypto_unregister_algs`, `crypto_mod_put`, `crypto_register_template`, `crypto_register_templates`, `crypto_unregister_template`, `crypto_unregister_templates`, `crypto_lookup_template`, `crypto_register_instance`, `crypto_unregister_instance`, `crypto_grab_spawn`, `crypto_drop_spawn`, `crypto_spawn_tfm`, `crypto_spawn_tfm2`.

## Control Flow
Algorithm providers register `crypto_alg` objects or templates. Template instances grab spawns, instantiate child transforms, queue async requests when needed, and complete requests through the common completion helper.

## Dependencies
Direct includes are `crypto/utils.h`, `linux/align.h`, `linux/cache.h`, `linux/crypto.h`, `linux/list.h`, `linux/types.h`, `linux/workqueue.h`.

## Integration Points
All crypto algorithm families, template code such as modes/wrappers, module autoload aliases, async queues, and notifier users.

## Risks
Registration lifetime, inherited flags, queue backlog handling, and alignment padding are central contracts. Bugs can expose stale algorithms, deadlock queues, or produce DMA-unsafe contexts.

## Test/Build Signals
Crypto manager selftests, module load/unload cycles, template instantiation tests, and async backlog tests are strong signals.
