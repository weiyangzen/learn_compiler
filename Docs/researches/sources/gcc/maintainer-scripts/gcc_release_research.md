# Research: sources/gcc/maintainer-scripts/gcc_release

**Purpose**

- Orchestrates GCC release and snapshot creation from Git checkout through tarball generation, diffs, uploads, and snapshot announcements.
- Encapsulates the release-manager workflow for prereleases, final releases, and branch snapshots.

**Important APIs/data structures**

- Major shell functions: `build_sources`, `build_tarfile`, `build_tarfiles`, `build_gzip`, `build_diffs`, `build_diff`, `upload_files`, `announce_snapshot`.
- Core state is carried in shell variables such as `RELEASE`, `GITBRANCH`, `WORKING_DIRECTORY`, `SOURCE_DIRECTORY`, `FILE_LIST`, `FINAL`, `SNAPSHOT`, and `LOCAL`.
- External tools include `git`, `tar`, `xz`, `gzip`, `diff`, `scp`, `ssh`, `mail`, `makeinfo`, and GCC's own `contrib/gcc_build`, `contrib/gcc_update`, and `contrib/gennews`.

**Control flow**

- Parses options for release vs snapshot mode, destination, final-release behavior, local-server behavior, old tarballs for diffs, and an optional local Git reference.
- Computes branch/release naming and target upload paths.
- `build_sources` clones the selected branch, optionally updates ChangeLogs and version files for final releases, tags the repository, strips `.git`, regenerates docs/news, and performs a sanity build to generate source-resident artifacts.
- Packaging steps build `.tar.xz`, optional `.gz`, and diff archives.
- Upload mode copies artifacts to the FTP area; snapshot mode also updates `LATEST-*`, emits README/index content, sends mail, and records the latest snapshot date.

**Dependencies**

- Assumes a GCC-specific repository layout and release process conventions.
- Requires working Git push/tag permissions for final releases and write access to the GCC FTP/web infrastructure when uploading.
- Depends on host build tools, TeX/Texinfo pieces, and the GCC build being healthy enough to regenerate generated files.

**Integration points**

- Touches source-repo state, generated docs, release tarballs, FTP directories, and announcement mail flow.
- Uses GCC-maintained helper scripts from `contrib/` and web/FTP conventions under `gcc.gnu.org`.

**Risks**

- High-impact operational script: it can push commits, create signed tags, upload public artifacts, and send announcements.
- Error handling is broad but imperative; partial failures can leave half-built working directories or partially uploaded snapshots.
- Final-release ChangeLog/version checks encode release-policy assumptions that can drift from current project practice.

**Test/build signals**

- Successful runs produce a clean source tree, a recorded Git revision in `LAST_UPDATED`, release tarballs, optional diff/gzip archives, and uploaded artifacts.
- Snapshot success additionally updates `LATEST-<branch>`, README/index pages, and the snapshot date file.
- Failures usually occur during clone/build/doc generation, release-news verification, tarball creation, or remote upload/tagging steps.
