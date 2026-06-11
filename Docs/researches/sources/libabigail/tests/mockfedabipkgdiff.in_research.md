# Research: sources/libabigail/tests/mockfedabipkgdiff.in

Source group: `group-004747-91b70f5493ff`
Grouped report: `Docs/researches/groups/group-004747-91b70f5493ff_research.md`

## `sources/libabigail/tests/mockfedabipkgdiff.in`
- Purpose: offline test wrapper for `fedabipkgdiff`; it monkey-patches Koji access so tests can run without network and read package artifacts from `tests/data/test-fedabipkgdiff`.
- Important symbols/config: `ABIPKGDIFF`, `FEDABIPKGDIFF`, `INPUT_DIR`, `OUTPUT_DIR`, `TEST_TOPDIR`; in-memory fixtures `packages`, `builds`, `rpms`; `DOWNLOAD_CACHE_DIR` created under test output; `run_fedabipkgdiff()` patches `koji.ClientSession`, `fedabipkgdiff.DEFAULT_KOJI_TOPURL`, `DEFAULT_ABIPKGDIFF`, and `get_download_dir`.
- Dependencies: Python stdlib (`os`, `tempfile`, import machinery), `six`, `unittest.mock.patch`; dynamically loads the real `fedabipkgdiff` source file via `load_source`.
- Integration role: provides a local Koji API surface through `MockClientSession` methods `getPackage`, `getBuild`, `listBuilds`, `getRPM`, `listRPMs`, then dispatches to `fedabipkgdiff_mod.main()`.
- Risks: fixture integrity is manual across three globals; lookup helpers use `[0]` and will raise on missing data; broad `except:` in `load_source` hides loader-specific failures; behavior depends on the real module exposing the patched names.
- Study notes: this is effectively a test double for Koji plus a launcher; adding new Fedora build scenarios means updating all three fixture tables consistently.
