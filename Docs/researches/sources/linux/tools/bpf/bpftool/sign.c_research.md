# Research: sources/linux/tools/bpf/bpftool/sign.c

## Purpose
`sign.c` supports signed BPF program loading in bpftool. It reads private keys and X.509 certificates, registers session keys, and creates detached CMS signatures over program instructions.

## Important APIs/Data Structures
Important functions are `register_session_key()` and `bpftool_prog_sign()`. The file uses OpenSSL `BIO`, `EVP_PKEY`, `X509`, and `CMS_ContentInfo` objects, SHA-256 digesting, and the Linux `add_key` syscall with `KEY_SPEC_SESSION_KEYRING`.

## Control Flow
`bpftool_prog_sign()` creates an input BIO from program instructions, reads the private key and certificate, builds a detached binary CMS object with a SHA-256 signer, finalizes it, computes the exclusive program hash, serializes the CMS signature into the caller-provided buffer, and updates signature size. `register_session_key()` reads a certificate, converts it to DER, and adds it to the session keyring.

## Dependencies
The file depends on OpenSSL headers and libraries, Linux keyctl UAPI, bpftool global paths such as `private_key_path` and `cert_path`, and `struct bpf_load_and_run_opts` from libbpf skeleton internals.

## Integration Points
`prog.c` calls this code during load/run flows that request signing or session key registration.

## Risks
OpenSSL API behavior differs before and after OpenSSL 3, handled by a compatibility macro. BIO creation, certificate format detection, CMS serialization size, and caller buffer capacity are all failure points. Signing policy is security-sensitive, so incorrect flags could change what data is covered.

## Test/Build Signals
Build requires OpenSSL development headers and keyctl syscall definitions. Runtime tests need valid PEM/DER certificates, private keys, and kernels/userspaces that enforce or accept signed BPF program loading.
