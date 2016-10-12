Model exists in the char_model sub folder of the ht_wars repository.

Directory contains two files:

**ht_wars_data_processing.py**: Takes no arguments. This file produces a file char_to_index.cpkl that contains a dictionary mapping from characters that appear in the #HashtagWars dataset to unique indices. It produces two folders training_tweet_pairs and testing_tweet_pairs containing numpy vectors for each hashtag in the dataset.

**ht_wars_char_model.py**: Usage - _python ht_wars_char_model.py [train/test]_ - The train parameter indicates the model will train on the hashtags available in the training_tweet_pairs directory and report accuracy statistics as it trains. The test parameter indicates the model will test on the hashtags available in the testing_tweet_pairs and report accuracy statistics.

The #HashtagWars dataset must be available, with the training_dir directory found in the local directory of the ht_wars_data_processing.py file. This is necessary for it to run correctly.