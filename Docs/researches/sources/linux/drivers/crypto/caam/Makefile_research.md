# Research: sources/linux/drivers/crypto/caam/Makefile

## Purpose
`drivers/crypto/caam/Makefile` maps CAAM Kconfig symbols to the actual object files that implement controller support, job rings, descriptor helpers, Crypto API algorithms, RNG, PKC, blob generation, queue-interface support, debugfs, and DPAA2 integration.

## Important APIs/data structures
- Build flags:
  - `ccflags-y := -DDEBUG` when `CONFIG_CRYPTO_DEV_FSL_CAAM_DEBUG=y`
  - `ccflags-y += -DVERSION=\"\"`
- Object selection lines:
  - `obj-$(CONFIG_CRYPTO_DEV_FSL_CAAM_COMMON) += error.o`
  - `obj-$(CONFIG_CRYPTO_DEV_FSL_CAAM) += caam.o`
  - `obj-$(CONFIG_CRYPTO_DEV_FSL_CAAM_JR) += caam_jr.o`
  - descriptor helper objects for `caamalg_desc.o` and `caamhash_desc.o`
- Composite object membership:
  - `caam-y := ctrl.o`
  - `caam_jr-y := jr.o key_gen.o`
  - optional additions such as `caamalg.o`, `caamhash.o`, `caamrng.o`, `caampkc.o`, and `blob_gen.o`
  - `dpaa2_caam-y := caamalg_qi2.o dpseci.o`

## Control flow
Makefile control flow is purely build-time. Kconfig symbols determine which aggregate targets are emitted, then per-target `-y` and `-$(CONFIG_)` lines decide which translation units compose each module. For example, `CONFIG_CRYPTO_DEV_FSL_CAAM_JR=y` creates `caam_jr.o` from `jr.o` and `key_gen.o`, while `CONFIG_CRYPTO_DEV_FSL_CAAM_CRYPTO_API=y` further folds `caamalg.o` into that same module. `blob_gen.c` is only linked into `caam_jr.o` when the hidden `CONFIG_CRYPTO_DEV_FSL_CAAM_BLOB_GEN` is enabled.

## Dependencies
- Directly consumes the Kconfig symbols defined in `Kconfig`.
- Implicitly depends on the kernel kbuild system for composite object handling.

## Integration points
- It is the build bridge between configuration (`Kconfig`) and implementation files such as `caamalg.c` and `blob_gen.c`.
- The `DEBUG` flag here controls whether CAAM sources compile their `dev_dbg()`/`print_hex_dump_debug()` instrumentation under `#ifdef DEBUG`.
- `CONFIG_DEBUG_FS` hooks in `debugfs.o` and `dpseci-debugfs.o` independently of the core CAAM feature toggles.

## Risks
- Because multiple logical features fold into the same composite objects, link composition can be non-obvious during debugging; a missing Kconfig symbol can remove a feature silently by omitting its source from `caam_jr.o`.
- The empty `VERSION` define suggests some legacy interface expectation; if downstream code relies on it being meaningful, this file does not supply that content.

## Test/build signals
- The Makefile is the definitive signal for which source files are expected to compile under a given configuration.
- `DEBUG` flag propagation is the build-time switch for enhanced CAAM logging.
- Reviewing the object map here is enough to infer that `caamalg.c` depends on the job-ring backend rather than the controller-only module.
