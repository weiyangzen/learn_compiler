# Research: sources/llvm-project/llvm/lib/Support/RandomNumberGenerator.cpp

Source group: `group-006388-9b2de14c11fd`
Grouped report: `Docs/researches/groups/group-006388-9b2de14c11fd_research.md`

## `sources/llvm-project/llvm/lib/Support/RandomNumberGenerator.cpp`
- Purpose: deterministic seeded RNG wrapper plus OS-backed random-byte acquisition.
- Important symbols: managed `cl::opt<uint64_t> Seed`, `initRandomSeedOptions`, `RandomNumberGenerator::{RandomNumberGenerator,operator()}`, `getRandomBytes`.
- Dependencies/integration: uses LLVM command-line/debug infrastructure, `ManagedStatic`, and platform entropy sources (`CryptGenRandom` or `/dev/urandom`).
- Risks/study notes: the class RNG is deterministic and explicitly not cryptographically secure; only `getRandomBytes()` targets OS entropy. Seeding mixes a global seed with caller salt via `std::seed_seq`, making runs reproducible when `-rng-seed` is fixed.
