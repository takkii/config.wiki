#### 現実の辞書探し

※ まっすぐと辞書のPATHが違います。

```markdown
# 辞書探し
・ load.ymlに辞書の場所を指定します
```

#### 辞書を読み込むための設定 (load.yml)

```markdown
# CSV Configuration Load PATH.

# Custom, $HOME/config path to go_straight.
# Folder_Load: '~/config/dict/'
# File_Load: '~/config/dict/ruby_dict.csv'

# Default, use vim-plug in real.
Folder_Load: '~/.neovim/plugged/config/dict/'
File_Load: '~/.neovim/plugged/config/dict/ruby_dict.csv'

# Use Private repo Phantom, Custom Folder/File PATH.
# Except_Folder_load: '~/phantom'
# Except_File_load: '~/phantom/phantom_error.log'

# Use Public repo Real, Please Make Folder.
Except_Folder_load: '~/real_log/'
Except_File_load: '~/real_log/real_error.log'

## Custom Settings
# Folder_Load: 'Custom Dictionary Path Setting'
# File_Load: 'Custom Dictionary Path Setting'

## Use ruby-dictionary3 Custom Folder/File PATH.
# Folder_Load: '~/ruby-dictionary3/autoload/source/'
# File_Load: '~/ruby-dictionary3/autoload/source/ruby_method_deoplete'
```

更新 : 2023/05/17