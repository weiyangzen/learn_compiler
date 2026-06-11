# Research: sources/libbpf/.github/workflows/vmtest.yml

Source group: `group-004751-6ebe846682a9`
Grouped report: `Docs/researches/groups/group-004751-6ebe846682a9_research.md`

## `sources/libbpf/.github/workflows/vmtest.yml`
- Purpose: reusable workflow to build a kernel, build `selftests/bpf`, and run them through vmtest.
- Key details: workflow-call inputs parameterize runner, arch, pahole, and LLVM version; runs in privileged container `ghcr.io/kernel-patches/runner:kbuilder-debian-x86_64`; reads `CHECKPOINT-COMMIT`, fetches kernel source, patches it, concatenates BPF selftest configs into `.config`, builds `vmlinux`, builds selftests, then runs vmtest with allowlist/denylist env.
- Dependencies/integration: heavily depends on external `libbpf/ci/*@v4` actions plus local `ci/diffs` and `ci/vmtest/configs`; exports `VMLINUX_BTF` and `VMLINUX` to downstream build/test steps.
- Risks/study notes: ABI/test results are tied to the checkpointed kernel tree and applied patches; config assembly uses `cat ... || :` for optional `config.vm`, so missing file is tolerated silently.
