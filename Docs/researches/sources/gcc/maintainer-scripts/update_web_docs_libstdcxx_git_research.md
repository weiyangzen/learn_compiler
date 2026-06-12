# Research: sources/gcc/maintainer-scripts/update_web_docs_libstdcxx_git

**Purpose**

- Publishes the prebuilt libstdc++ "inner" HTML documentation from the GCC Git repository to the GCC onlinedocs web area.
- Synchronizes only that subtree and prunes removed files while preserving selected external web assets.

**Important APIs/data structures**

- Variables: `GITROOT`, `GETTHIS`, `WWWDIR`, and `FILTER`.
- External tools: `git archive`, `tar`, `rsync`, and `egrep`.

**Control flow**

- Ensures the destination directory exists.
- Creates a temporary work directory, extracts `libstdc++-v3/doc/html` from the `master` branch using `git archive`, and changes into that subtree.
- Runs `rsync -ahv --delete-after` to mirror content into the web directory while excluding images, `libstdc*`, and `latest-doxygen`.
- Filters noisy rsync output and reports nonzero rsync exit status before cleaning up.

**Dependencies**

- Requires Git access to the GCC repository and `rsync`.
- Assumes the GCC web server layout under `/www/gcc/htdocs/onlinedocs/libstdc++`.

**Integration points**

- Complements broader web-doc publishing by updating just the libstdc++ "inner" docs subtree.
- Uses a read-only archive extraction path instead of building docs.

**Risks**

- Operates directly on a web-serving directory and uses `--delete-after`, so an incorrect source subtree would remove published files.
- Hard-coded exclusions preserve some content from other publishing flows; those contracts are implicit rather than validated.

**Test/build signals**

- Normal runs show rsync activity minus filtered noise and leave the target directory synchronized.
- Nonzero rsync status is explicitly surfaced after the copy.
