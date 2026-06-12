# Research: sources/linux/drivers/crypto/intel/keembay/keembay-ocs-ecc.c

## Purpose
This file implements the Keem Bay OCS ECC driver, exposing hardware-accelerated ECDH over NIST P-256 and P-384 through the Linux KPP/Crypto Engine framework.

## Important APIs/Data Structures
- `struct ocs_ecc_dev` stores MMIO base, IRQ completion, crypto engine, and list membership for the device.
- `struct ocs_ecc_ctx` stores the bound device, selected curve, and private key.
- Hardware orchestration helpers include `ocs_ecc_wait_idle()`, `ocs_ecc_write_cmd_and_data()`, `ocs_ecc_trigger_op()`, and readback helpers for `CX`/`CY`.
- Request-facing entry points are `kmb_ocs_ecdh_set_secret()`, `kmb_ocs_ecdh_generate_public_key()`, and `kmb_ocs_ecdh_compute_shared_secret()`.

## Control Flow
- Probe allocates the device, maps registers, requests an IRQ, inserts the device into a global list, starts a `crypto_engine`, and registers two KPP algorithms.
- Transform initialization binds the first available device and resolves the curve object via `ecc_get_curve()`.
- Secret setup validates the ECDH packet, generates a private key if absent, and stores it in canonical digit order.
- Public key generation and shared-secret computation both queue work to `crypto_engine`; `kmb_ocs_ecc_do_one_request()` dispatches to either `kmb_ecc_do_public_key()` or `kmb_ecc_do_shared_secret()`.
- The hardware core centers on `kmb_ecc_point_mult()`, which writes curve parameters and operands into the engine, triggers scalar multiplication, then reads the result point back.
- The driver also implements partial and full public-key validation using hardware-assisted modular arithmetic before accepting peer keys.

## Dependencies
- Crypto subsystems for ECC, ECDH, KPP, RNG, and `crypto_engine`.
- Linux ECC helper library functions like `vli_cmp`, `ecc_alloc_point`, and `ecc_swap_digits`.
- Platform-device, MMIO, IRQ, OF, and completion infrastructure.

## Integration Points
- Matches OF compatible `intel,keembay-ocs-ecc`.
- Registers KPP algorithms `ecdh-nist-p256` and `ecdh-nist-p384` with `-keembay-ocs` driver names and module aliases.
- Uses the standard Linux ECDH parameter blob, so it plugs into existing KPP users transparently.

## Risks
- The code assumes a single device and uses the first element of a global list; multi-device scaling is not designed.
- Key validation is security-critical. Any bug in coordinate-length handling, endian conversion, or point validation would directly affect ECDH safety.
- The driver mixes polling (`ocs_ecc_wait_idle`) with interrupt-completed operations; mismatched engine state could deadlock requests.
- Random side-channel-resistance data and private keys must be generated correctly; RNG failure becomes a hard functional failure.

## Test/Build Signals
- Built when `CONFIG_CRYPTO_DEV_KEEMBAY_OCS_ECC` is enabled.
- Runtime success is signaled by platform probe plus KPP registration for P-256 and P-384.
- Important tests include generated-public-key flow, shared-secret agreement against software reference, invalid-public-key rejection, and interrupt completion under load.
