# Research: sources/linux/drivers/platform/cznic/turris-omnia-mcu-keyctl.c

## Purpose
This optional feature exposes the Turris Omnia MCU's board-unique ECDSA signing capability through the Linux keyctl asymmetric-key interface.

## Important APIs/Data Structures
`omnia_signing_key_subtype` describes a 256-bit key, SHA-256 input size, 64-byte signature, 33-byte public key, and callbacks for public-key retrieval and signing. The MCU stores signing state in `struct omnia_mcu`: completion, `sign_lock`, `sign_requested`, `sign_err`, signature buffer, and public key.

## Control Flow
Registration returns immediately if `OMNIA_FEAT_CRYPTO` is absent. Otherwise it reads the public key, initializes locking and completion, requests the `OMNIA_INT_MESSAGE_SIGNED` nested IRQ through the GPIO helper, and creates a devm-managed Turris signing key with a serial-number description.

Signing checks that no signature is already pending, sends `OMNIA_CMD_CRYPTO_SIGN_MESSAGE` with a SHA-256 digest, requires a nonzero immediate reply, marks signing requested, and waits for the interrupt completion. The IRQ handler collects the signature with `OMNIA_CMD_CRYPTO_COLLECT_SIGNATURE`, stores the result or error while holding `sign_lock`, clears `sign_requested`, and completes the waiter. Successful signing copies out the signature and wipes the stored buffer.

## Dependencies
The file depends on the MCU GPIO IRQ helper, completion and mutex APIs, SHA-256 size constants, I2C command helpers, Linux key subsystem, and `turris-signing-key` helper API.

## Integration Points
The base MCU probe calls `omnia_mcu_register_keyctl` after GPIO registration. Userspace accesses the created key through the global `.turris-signing-keys` keyring and keyctl signing operations.

## Risks
Only one signing request may be in flight; concurrent requests return `-EBUSY`. If the interrupt is lost, signing waits interruptibly until a signal returns `-EINTR`, leaving pending state to be resolved by a later IRQ. Public key length and signature length are firmware contracts. The feature assumes board serial number is meaningful for key description.

## Test/Build Signals
Build with `CONFIG_TURRIS_OMNIA_MCU_KEYCTL` and signing-key helper. Test absence of crypto feature, public-key read length validation, IRQ request failure, key creation, valid keyctl sign operations, concurrent signing `-EBUSY`, interrupt-collected errors, signal interruption, and signature buffer zeroing after use.
