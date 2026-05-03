# gcc-runtime (xlings-res mirror)

GCC runtime libraries (libstdc++, libgcc_s, libgomp, libatomic, libitm,
libquadmath, libssp) extracted from the matching `xim:gcc` tarball, so
xlings can install them without pulling the full GCC compiler.

Required by virtually every C++ binary on Linux, including those built
with Clang (since Clang on Linux defaults to libstdc++).

Tarballs are published under tag `<gcc-version>` (e.g. `15.1.0`),
asset naming follows the XLINGS_RES convention:

    gcc-runtime-<gcc-version>-linux-x86_64.tar.gz
