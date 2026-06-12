# Research: sources/linux/include/uapi/linux/virtio_crypto.h

## Purpose

`virtio_crypto.h` defines the virtio crypto accelerator ABI. It specifies service classes, control queue requests for session lifecycle, data queue request headers and parameter blocks, algorithm IDs, status codes, and device configuration capabilities.

## Important APIs/Data Structures

- Service IDs and opcode construction: `VIRTIO_CRYPTO_SERVICE_*` and `VIRTIO_CRYPTO_OPCODE(service, op)`.
- Control request header: `struct virtio_crypto_ctrl_header` with create/destroy session opcodes for cipher, hash, MAC, AEAD, and akcipher services.
- Session parameter structs: cipher, hash, MAC, AEAD, RSA, ECDSA, akcipher, algorithm chaining, symmetric create, and destroy-session payloads.
- Control queue request: `struct virtio_crypto_op_ctrl_req` wraps the header and one session request union.
- Data request header: `struct virtio_crypto_op_header` with operation opcodes for cipher/hash/MAC/AEAD/akcipher operations.
- Data parameter/request structs: cipher, hash, MAC, algorithm-chain, symmetric, AEAD, and akcipher data requests.
- Status codes: `VIRTIO_CRYPTO_OK`, `ERR`, `BADMSG`, `NOTSUPP`, `INVSESS`, `NOSPC`, and `KEY_REJECTED`.
- Device config: `struct virtio_crypto_config` reports hardware readiness, max data queues, service masks, algorithm masks, key length limits, akcipher algorithms, and max request content size.

## Control Flow

Userspace or guest drivers negotiate the device, inspect `virtio_crypto_config`, create sessions on the control virtqueue, receive a session ID, then submit data operations on data virtqueues using that session ID. Destroy-session requests release state. Algorithm chaining combines cipher and hash/MAC processing with explicit offsets and lengths. Status is returned in `struct virtio_crypto_inhdr`.

## Dependencies

The header includes `<linux/types.h>`, `<linux/virtio_types.h>`, `<linux/virtio_ids.h>`, and `<linux/virtio_config.h>`. It uses little-endian fields for request payloads and virtio conventions for queue layout.

## Integration Points

- Guest crypto drivers use this ABI to offload symmetric, hash, MAC, AEAD, and asymmetric operations.
- Host implementations map service/algorithm masks to actual cryptographic backends.
- Session IDs link control-queue setup to data-queue execution.
- Max data queue count integrates with virtqueue provisioning and parallel request dispatch.

## Risks

Algorithm IDs, key lengths, IV lengths, AAD lengths, and source/destination lengths must match the negotiated service masks and backend limits. Deprecated akcipher sign/verify opcodes still exist and must be handled for compatibility. Incorrect session lifecycle handling can leak accelerator state or produce invalid-session errors. Crypto payloads are security-sensitive; accepting unsupported algorithms or malformed lengths can cause data corruption or vulnerability exposure.

## Test/Build Signals

Build validation should check struct sizes, union padding, and UAPI inclusion. Runtime tests should cover config capability masks, session create/destroy for each service, encrypt/decrypt/hash/MAC/AEAD/akcipher data operations, invalid session IDs, unsupported algorithm handling, queue selection, and max-size enforcement.
