# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/crypto_sanity.c

## Purpose
Sanity-checks BPF crypto helpers against Linux AF_ALG AES ECB encryption/decryption behavior.

## Important APIs/data structures
Uses `crypto_sanity` and `crypto_basic` skeletons, AF_ALG sockets (`sockaddr_alg`, `sendmsg`, `accept`), `crypto_key`, `plain_text`, and global transform/op FDs.

## Control flow
`init_afalg` creates an AF_ALG transform socket, sets key material, and accepts an operation FD. `do_crypt_afalg` encrypts or decrypts data through the kernel crypto API. The tests load BPF skeletons, compare BPF-generated crypto results with AF_ALG output, and clean up descriptors.

## Dependencies
Requires AF_ALG, AES ECB support, crypto BPF helper support, networking helper headers, and generated skeletons.

## Integration points
Uses the kernel crypto API as the userspace oracle for BPF crypto helper correctness.

## Risks
Missing crypto algorithms or permissions cause setup failure unrelated to BPF logic.

## Test/build signals
Success is matching ciphertext/plaintext between BPF and AF_ALG paths and clean skeleton execution.
