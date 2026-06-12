# Research: sources/linux/drivers/crypto/inside-secure/safexcel.h

## Purpose
- Defines the SafeXcel EIP97/EIP197 hardware register map, descriptor formats, context record layout, algorithm capability bits, ring structures, driver-private state, and the callback contract used by the SafeXcel driver family.
- Serves as the umbrella hardware-and-core header that all SafeXcel algorithm implementations and the top-level driver rely on.

## Important APIs/Data Structures
- Register and version macros cover HIA, DFE/DSE, PE, global, TRC/cache, firmware scratchpad, and PCI development-board control spaces for both EIP97 and EIP197 layouts.
- `struct safexcel_context_record`, `struct safexcel_control_data_desc`, `struct safexcel_command_desc`, `struct safexcel_result_desc`, and `struct result_data_desc` define the hardware-visible context and descriptor formats.
- `struct safexcel_token` plus its opcode/instruction macros describe how algorithm implementations build hardware token streams embedded in command descriptors.
- `struct safexcel_desc_ring`, `struct safexcel_ring`, `struct safexcel_crypto_priv`, and `struct safexcel_context` define the software state used for ring management, request queues, workqueues, device configuration, and per-algorithm callbacks.
- Declares helper APIs such as `safexcel_dequeue()`, `safexcel_complete()`, `safexcel_invalidate_cache()`, descriptor builders, ring indexing helpers, and `safexcel_hmac_setkey()`.
- Exposes a very large set of `extern struct safexcel_alg_template` declarations for algorithms implemented across the broader SafeXcel driver family.

## Control Flow
- This header is declarative, but it shapes every runtime path in `safexcel.c`: hardware probing decodes version/option fields here, queueing uses the ring/context structs here, and algorithms use the descriptor/token/context formats here to build requests.
- The `struct safexcel_context` callback pair `send()` and `handle_result()` is the central control-flow abstraction: `safexcel.c` schedules generic ring work while algorithm modules provide the per-request semantics.

## Dependencies
- Includes Crypto API public and internal headers, SHA-family headers, and Linux types.
- Assumes many algorithm implementation units exist elsewhere in the SafeXcel driver family; this header is broader than the single `safexcel.c` file listed in the task.

## Integration Points
- Bridges hardware description and software orchestration: `safexcel.c` consumes its ring/device definitions, while algorithm modules consume its descriptor, token, and callback definitions.
- Unifies platform and PCI variants by exposing both generic hardware register helpers and dev-board-specific constants in one place.
- The `safexcel_alg_template` wrapper lets the driver register skcipher, AEAD, and ahash objects from one homogeneous global array.

## Risks
- The header is extremely broad; changes to a shared struct like `safexcel_context_record` or `safexcel_ring` can ripple across many driver files and many algorithm implementations.
- Many declarations refer to helpers and algorithm templates defined outside the listed subset, so understanding or changing this interface safely requires tight synchronization with the rest of the SafeXcel driver family.
- Packed descriptor/context structures and dense bitfield macros are hardware contracts; accidental layout or constant drift would cause silent device misprogramming.

## Test/Build Signals
- Build correctness is signaled by consistent compilation across the core driver and all algorithm modules that depend on these declarations.
- Runtime correctness depends on hardware version detection, descriptor construction, and callback dispatch all agreeing with the formats defined here.
- The large list of `extern` algorithm templates is also a linkage signal: if the broader SafeXcel driver set is incomplete, link failures or missing registration coverage will expose it quickly.
